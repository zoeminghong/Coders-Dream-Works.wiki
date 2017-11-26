[所有表结构说明](http://blog.csdn.net/hj7jay/article/details/51302829)

[获取当前节点以及下一步路径或节点的整个过程](http://www.cnblogs.com/zmc/p/7365554.html)

[组织结构](http://craft6.cn/detail/activiti_command.do)

[业务主键](http://www.cnblogs.com/cxyj/p/3893631.html)

[一些提示](http://blog.csdn.net/bluejoe2000/article/details/41800889)

[通过，驳回，会签，转办](http://blog.csdn.net/artaganan8/article/details/77837806)

创建一个processInstance

```java
//businessKey是唯一的
//该步骤会在act_hi_proinst表创建一条数据
runtimeService.startProcessInstanceByKey("processDefinitionKey","businessKey");
```

首先是根据流程ID获取当前任务：

```java
List<Task> tasks = taskService.createTaskQuery().processInstanceId(procInstanceId).list();
```

删除任务

```java
commandContext.getTaskEntityManager().deleteTask(taskEntity, "node jump", false);
```

删除任务

```java
taskEntity.getExecution().remove();
```

删除ACT_RU_EXCUTION中的数据

```java
executionEntityManager.deleteProcessInstance(executionId, reason, false);
```

删除ACT_RU_TASK中的数据

```java
taskService.deleteTask(taskId, false);
```

操作acat_hi_actinst表的结束时间

```java
commandContext.getHistoryManager().recordActivityEnd(taskEntity.getExecution());
```

在Activiti中Execution和ProcessInstance都用于获取当前流程实例的相关信息。

当流程中没有分支时，Execution等同于ProcessInstance，甚至连ID也相同；
当流程中存在分支(fork, parallel gateway)，则在分支口会形成子Execution，在下一个gateway才会合并(joined)

ProcessDefinition是指bpnm文件信息

```java
ProcessDefinition processDefinition = repositoryService.createProcessDefinitionQuery().processDefinitionKey("leave").singleResult();
```

ProcessInstance是实例化进程

```java
ProcessInstance processInstance = formService.submitStartFormData(processDefinition.getId(), variables);
```

taskEnityManager任务实体管理器，进行task操作

taskEntity是task的数据库操作

认领任务，完成任务

```Java
taskService.claim(task.getId(), "fozzie");
taskService.complete(task.getId());
```

```java
List<Task> tasks = taskService.createTaskQuery().processInstanceId(processInstance.getId()).list();
System.out.println(tasks.size());
ProcessDefinitionEntity def = (ProcessDefinitionEntity) ((RepositoryServiceImpl)repositoryService).getDeployedProcessDefinition(tasks.get(0).getProcessDefinitionId());
//获取process所有节点
List<ActivityImpl> activitiList = def.getActivities();
System.out.println(activitiList.size());
//获取当前task的excutiionId
String excId = tasks.get(0).getExecutionId();
ExecutionEntity execution = (ExecutionEntity) runtimeService.createExecutionQuery().executionId(excId).singleResult();
//当前执行任务id
String activitiId = execution.getActivityId();
```

**Repository Service** 提供了管理和控制发布包和流程的定义操作。如：部署流程定义；查询引擎中的已有发布包和流程定义；暂停或激活发布包；获取发布包中的资源，如xml文件或是流程图片等。

**Runtime Service** 负责启动一个流程顶的新实例。对于每个流程定义来说，同一个时间内，可以有多个实例在执行。runtime service还可以用于获取和保存流程实例中的变量。或是用于查询流程实例，执行实例，触发实例等。

**Task Service** 任务相关的服务。包含功能：查询分配给用户或用户组的任务的信息；创建独立运行于流程实例外的任务；手段设置任务与用户的关联关系；认领(claim)任务， 完成(complete)任务等。

**Identity Service** 负责管理（创建，更新，删除，查询...）群组和用户。注意，activiti执行时不会对用户执行检查。任务可以分配给任何人，无论这个用户是否存在。

**Form Service** 表单服务。可选的。提供启动表单和任务表单两个概念。即在流程实例启动前展示给用户的，和完成任务时展示给用户的两种表单。注意，这是个可选服务，表单不一定需要嵌入到流程定义中。

**History Service** 历史数据服务。执行流程时，引擎会保存如实例启动时间，任务参与者，完成时间，执行路径等数据。Histroy Service通过查询功能获取这些数据。

**Management Service** 管理服务。提供查询和管理异步操作的功能。异步操作的用途包含定时器，延迟，暂停，激活等。

流程的挂起与激活

```java
// 挂起流程。流程将无法新建实例，继续执行，异步操作。
repositoryService.suspendProcessDefinitionByKey("vacationRequest");
try {
  runtimeService.startProcessInstanceByKey("vacationRequest");
} catch (ActivitiException e) {
  e.printStackTrace(); // 无法再启动该定义流程的实例
}
// 重新激活流程
repositoryService.activateProcessDefinitionByKey("vacationRequest");
```

获取所有的Manger对象

```java
Context.getCommandContext()
```

ACT_HI_ACTINST保存了所有节点的创建与结束时间

ACT_HI_TASKINST保存了task节点记录,taskId就保存在这里，如果需要获取被完成的数据，都可以通过这个获取

ACT_RU_EXECUTION 代办任务查询记录表，还未完成的任务都在这里面。其涉及外键有act_ru_execution、act_re_prodef

根据taskId获取Task

```java
Task task1=taskService.createTaskQuery().taskId("5001").singleResult();
//获取未完成任务
Task task1=taskService.createTaskQuery().list();
```
### 子流程

内容：

异常启动事件

取消结束事件

子流程不能直接返回值给与主流程，只有通过边界事件

类似于一个类中的私有方法，只能被当前类调用

### 边界事件

```Xml
<boundaryEvent id="boundaryEvent1" name="Error" attachedToRef="subprocessPay">
  <errorEventDefinition errorRef="PAYMENT_REJECT"></errorEventDefinition>
</boundaryEvent>
//子流程会抛出一个PAYMENT_REJECT的异常事件
<sequenceFlow id="flow1" sourceRef="boundaryEvent1" name="捕获子流程的异常事件" targetRef="otherTask"></sequenceFlow>
```

边界事件直接使用sequenceFlow连接接收方

```xml
    <boundaryEvent id="boundaryerror1" name="Error" attachedToRef="servicetask1">
      <errorEventDefinition errorRef="AIA_ERROR_99"></errorEventDefinition>
    </boundaryEvent>
    <userTask id="usertask1" name="处理异常"></userTask>
    <sequenceFlow id="flow3" sourceRef="boundaryerror1" targetRef="usertask1"></sequenceFlow>
```

消息边界事件

使用runtimeService进行触发消系边界事件

```xml
<message id="MSG_HELP" name="MSG_协助处理"></message>
<boundaryEvent id="boundaryMessage" name="Message" attachedToRef="servicetask1" cancelActivity="true">
      <messageEventDefinition messageRef="MSG_HELP"></messageEventDefinition>
</boundaryEvent>
```

cancelActivity属性：

true：在消息边界事件触发后，取消一次注册的消息事件

false：在消息边界事件触发后，仍然保留已注册的消息事件

```java
ExecutionQuery executionQuery = runtimeService.createExecutionQuery();
Execution execution = executionQuery.messageEventSubscriptionName("MSG_协助处理").singleResult();
assertNotNull(execution);
//触发消息事件
runtimeService.messageEventReceived("MSG_协助处理", execution.getId());
```

信号边界事件

跟消息边界事件类似

```xml
<signal id="MSG_HELP" name="MSG_协助处理"></signal>
<boundaryEvent id="boundaryMessage" name="Message" attachedToRef="servicetask1" cancelActivity="true">
      <signalEventDefinition signalRef="S_HELP"/>
</boundaryEvent>
```

```java
runtimeService.signalEventReceived("signalName");
```

### 调用活动

把一个通用的方法提取到一个独立的类中供所有的类使用

与子流程不同的是：调用活动是以引用的方式将一个流程作为主流程的一个活动，当输出流到达调用活动时引擎会自动启动一个独立流程实例。使用`"<callActivity>"`代替`"<subProcess>"`

```xml
<callActivity id="callactivity-payment" name="pay" calledElement="payment"> //调用活动的名称就是payment
  //传递给调用活动的参数
  <extensionElements>
  	 <activiti:in source="applyUserId" target="applyUserId">		    </activiti:in>
        <activiti:in source="listing" target="usage"></activiti:in>
        <activiti:in source="amountMoney" target="amountMoney"></activiti:in>
  </extensionElements>
</callActivity>
```

### 事件子流程

与子流程类似，只是不能直接启动，而是要有其他的事件触发启动。

```xml
<sequenceFlow id="flow-treasurerAudit" name="财务不同意" sourceRef="exclusivegateway-treasurerAudit" targetRef="errorendevent2">
        <extensionElements>
          <activiti:executionListener event="take" class="me.kafeitu.activiti.chapter10.listeners.HandleErrorInfoForPaymentListener"></activiti:executionListener>//设置一个满足conditionExpression条件的监听器，通过该监听器，来进行值的传递
        </extensionElements>
	<conditionExpression xsi:type="tFormalExpression"><![CDATA[${treasurerApproved == 'false'}]]></conditionExpression>
</sequenceFlow>
<endEvent id="errorendevent2" name="End">
	<errorEventDefinition errorRef="PAYMENT_REJECT"></errorEventDefinition>
</endEvent>

<subProcess id="catchErrorForPayment" name="捕获付费子流程异常" triggeredByEvent="true">//事件子流程比普通子流程多了triggeredByEvent="true"
      <startEvent id="errorstartevent1" name="Error start">
        <errorEventDefinition errorRef="PAYMENT_REJECT"></errorEventDefinition>
      </startEvent>
      <serviceTask id="recordErrorInfo" name="记录异常信息" activiti:expression="${execution.setVariable('ERROR_INFO', message)}"></serviceTask>
      <endEvent id="endevent6" name="End"></endEvent>
      <sequenceFlow id="flow29" sourceRef="recordErrorInfo" targetRef="endevent6"></sequenceFlow>
      <sequenceFlow id="flow34" sourceRef="errorstartevent1" targetRef="recordErrorInfo"></sequenceFlow>
    </subProcess>
```

```java
public class HandleErrorInfoForPaymentListener implements ExecutionListener {

    private static final long serialVersionUID = 1L;

    @Override
    public void notify(DelegateExecution execution) throws Exception {
        String currentActivityId = execution.getCurrentActivityId();
        if ("exclusivegateway-treasurerAudit".equals(currentActivityId)) {
            execution.setVariable("message", "财务审批未通过");
        } else if ("exclusivegateway-generalManagerAudit".equals(currentActivityId)) {
            execution.setVariable("message", "总经理审批未通过");
        }
    }

}
```

SQL方式检索

```java
List<HistoricTaskInstance> tasks = historyService.createNativeHistoricTaskInstanceQuery()
        .sql("select * from " + managementService.getTableName(HistoricTaskInstance.class)+" H where H.END_TIME_ is not null and H.ASSIGNEE_ like #{organid} order by H.END_TIME_ desc")
        .parameter("organid", "%"+organid+"%")
        .listPage(pagin.getStartResult(), pagin.getPageSize());
```

```java
List<HistoricTaskInstance> tasks = historyService.createHistoricTaskInstanceQuery().taskAssignee(organid)                                          .orderByHistoricActivityInstanceStartTime().desc().listPage(pagin.getStartResult(), pagin.getPageSize());
```