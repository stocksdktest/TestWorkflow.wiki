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
            * TODO：@欧阳  介绍对应项目的分支管理
    * 测试任务的管理与调度
        * 基于 Airflow
        * https://github.com/stocksdktest/TestWorkflow
        * Workflow 代表一次测试任务，通过 RunnerConfig 描述测试任务的配置
            * 其中 Workflow 通过一个 DAG 图描述，图中的每个节点 Airflow 中称之为 operator
            * 每个 operator 在初始化时指定对应的 queue，每个 Airflow worker 会监听特定的 queue，通过这种机制来实现任务的调度
            * AndroidRunnerOperator & IOSRunnerOperator 基本上就是通过 ssh 的形式启动对应平台上的应用，并传入 TestRunnerConfig，阻塞等待直至应用运行完成
        * TODO：@欧阳 介绍前端页面提交任务是怎么生成测试任务的
