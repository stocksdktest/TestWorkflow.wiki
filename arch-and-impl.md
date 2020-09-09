* 虚拟机的管理
    * 对于 kubevirt 的改造
        * 基于 kubevirt/hook：在 kubevirt 将 VirtualMachineInstance 转换为 Libvirt XML 的过程中，定制XML 的结构 
        * 基于 K8s MutatingWebHook：https://github.com/lxs137/k8s-sidecar-injector
        * port MacOS
            * 实现的原理：https://github.com/kubevirt/kubevirt/issues/2763
            * 具体代码： https://github.com/lxs137/droidvirt-sidecar/tree/master/osx-hook-sidecar
        * Airflow worker sidecar：
            * 虚拟机与 Airflow worker 一一对应，通过 k8s-sidecar-injector 将对应的容器以 sidecar 的形式注入到对应 Pod 中
    * 对应的虚拟机启动流程：
        * kubectl 提交 VirtualMachineInstance CRD
        * kubevirt/virt-api 将 VirtualMachineInstance 转换为 Pod
        * MutatingWebHook 拦截 Pod 创建请求，注入 sidecar 以及 Volume 等信息
        * kubevirt/virt-launcher 将 VirtualMachineInstance/domain 转换为 Libvirt XML
        * kubevirt/hook 拦截 Libvirt XML，注入 boot-loader，VNC 配置等信息
* 测试流程的管理
    * 测试框架
        * 测试任务的配置
            * https://github.com/stocksdktest/TestWorkflow/blob/master/plugins/protos/config.proto
        * Android
            * 基于 AndroidJUnitRunner
                * 通过 TestcaseFilter，根据 TestcaseConfig 确定哪些 Testcase 需要运行：https://github.com/stocksdktest/AndroidTestRunner/blob/master/app/src/androidTest/java/com/chi/ssetest/TestcaseFilter.java
                * 通过 TestcaseConfigRule，实现 Testcase 的多次运行：https://github.com/stocksdktest/AndroidTestRunner/blob/master/app/src/androidTest/java/com/chi/ssetest/setup/TestcaseConfigRule.java
                * 通过 TestcaseExecutionListener 获取测试结果，存入数据库：https://github.com/stocksdktest/AndroidTestRunner/blob/master/app/src/androidTest/java/com/chi/ssetest/TestcaseExecutionListener.java
        * IOS
            * 基于 XCTest （有点 hack，通过 Object-C 实现 Swift 中一些方法的重写）
                * 重写 XCTestCase 的 beforeAll 方法，根据 TestcaseConfig 确定哪些 Testcase 需要运行
                * 重写 XCTestCase 的 invokeTest 方法，实现 Testcase 的多次运行
                * https://github.com/stocksdktest/IOSTestRunner/tree/master/IOSTestRunnerTests/base
    * 构建待测应用
        * 基于 drone 搭建 CI 平台
            * github 项目 tag 创建触发 drone 构建，最终生成待测应用
                * https://github.com/stocksdktest/AndroidTestRunner
                * https://github.com/stocksdktest/IOSTestRunner
            * drone构建过程的配置：https://github.com/stocksdktest/AndroidTestRunner/blob/master/.drone.yml
            * 分支管理，Android同IOS，下面以AndroidTestRunner为例。假设SDK版本分别为v1,v2..vi..
                1. 测试人员 fork  AndroidTestRunner代码到自己仓库并clone到本地;
                2. 对于SDK vi接口，测试人员编写符合测试框架规范的测试用例代码`com.chi.ssetest.cases.*java`;
                3. 本地IDE编译通过后将测试用例代码Cases vi提交到GitHub上，并发起Pull Request;
                4. 核审人员merge合规范的代码并给该版本打上一个`tag;`
                5. 自动触发或由Airflow Operator触发Drone CI根据选择的tag执行构建pipeline，完成代码构建和打包APK vij的过程（SDK Vi的第j版本APK）;
                6. 测试人员通过Web UI或直接编写Python代码定义测试计划脚本vij，并提交到Airflow引擎中，Airflow Scheduler驱动Airflow Worker按工作流执行测试任务。            
    * 测试任务的管理与调度
        * 基于 Airflow
        * https://github.com/stocksdktest/TestWorkflow
        * Workflow 代表一次测试任务，通过 RunnerConfig 描述测试任务的配置
            * 其中 Workflow 通过一个 DAG 图描述，图中的每个节点 Airflow 中称之为 operator
            * 每个 operator 在初始化时指定对应的 queue，每个 Airflow worker 会监听特定的 queue，通过这种机制来实现任务的调度，目前有三个 queue（android, osx, worker），可分为两类：
                * 其中 android & osx 这两个 queue 对应的 worker `以 sidecar 的形式被 k8s-sidecar-injector 注入到对应的虚拟机进程所处的 pod 中`, 因此这类 worker 的并发任务处理能力与虚拟机数量一一对应
                * 对于 worker 这个 queue，目前只有一个 pod 监听，但采用多进程的方式，多进程可并发地处理任务
                * 除了 AndroidRunnerOperator & IOSRunnerOperator，其他的 operator 都是被提交到 worker 这个 queue 中被调度执行
            * AndroidRunnerOperator & IOSRunnerOperator 基本上就是通过 ssh 的形式启动对应平台上的应用，并传入 TestRunnerConfig，阻塞等待直至应用运行完成
        * 前端页面提交测试任务的生成：
             * 在`TestWorkflow.dag`文件夹中存放多个测试计划类型的脚本模板，模板预定义了测试任务的DAG组成结构，如组成DAG的Operator类型和依赖结构。DAG模板和Operator的更详细说明可以见[DAG-Design](https://github.com/stocksdktest/TestWorkflow/blob/dev/DAG-Design.md)
             * 前端选择测试计划类型和测试用例参数，通过Airflow的RESTful接口将参数传递给类型对应的DAG脚本并触发测试任务的执行：https://airflow.apache.org/docs/stable/rest-api-ref ,接口返回测试任务的计划调度时间T1，T1将作为JobID作为前端检索测试结果的索引
             * DAG 脚本解析传入的参数为RunnerConfig和Operator的参数