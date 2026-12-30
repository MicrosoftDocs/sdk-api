---
UID: NF:taskschd.IRegisteredTask.get_LastTaskResult
title: IRegisteredTask::get_LastTaskResult (taskschd.h)
description: Gets the results that were returned the last time the registered task was run.
helpviewer_keywords: ["IRegisteredTask interface [Task Scheduler]","LastTaskResult property","IRegisteredTask.LastTaskResult","IRegisteredTask.get_LastTaskResult","IRegisteredTask::LastTaskResult","IRegisteredTask::get_LastTaskResult","LastTaskResult property [Task Scheduler]","LastTaskResult property [Task Scheduler]","IRegisteredTask interface","get_LastTaskResult","taskschd.iregisteredtask_lasttaskresult","taskschd/IRegisteredTask::LastTaskResult","taskschd/IRegisteredTask::get_LastTaskResult"]
old-location: taskschd\iregisteredtask_lasttaskresult.htm
tech.root: taskschd
ms.assetid: a16b0b01-109b-44ae-8318-dbc5d6728e17
ms.date: 12/05/2018
ms.keywords: IRegisteredTask interface [Task Scheduler],LastTaskResult property, IRegisteredTask.LastTaskResult, IRegisteredTask.get_LastTaskResult, IRegisteredTask::LastTaskResult, IRegisteredTask::get_LastTaskResult, LastTaskResult property [Task Scheduler], LastTaskResult property [Task Scheduler],IRegisteredTask interface, get_LastTaskResult, taskschd.iregisteredtask_lasttaskresult, taskschd/IRegisteredTask::LastTaskResult, taskschd/IRegisteredTask::get_LastTaskResult
req.header: taskschd.h
req.include-header: 
req.target-type: Windows
req.target-min-winverclnt: Windows Vista [desktop apps only]
req.target-min-winversvr: Windows Server 2008 [desktop apps only]
req.kmdf-ver: 
req.umdf-ver: 
req.ddi-compliance: 
req.unicode-ansi: 
req.idl: 
req.max-support: 
req.namespace: 
req.assembly: 
req.type-library: 
req.lib: Taskschd.lib
req.dll: Taskschd.dll
req.irql: 
targetos: Windows
req.typenames: 
req.redist: 
ms.custom: 19H1
f1_keywords:
 - IRegisteredTask::get_LastTaskResult
 - taskschd/IRegisteredTask::get_LastTaskResult
dev_langs:
 - c++
topic_type:
 - APIRef
 - kbSyntax
api_type:
 - COM
api_location:
 - taskschd.dll
api_name:
 - IRegisteredTask.LastTaskResult
 - IRegisteredTask.get_LastTaskResult
---

# IRegisteredTask::get_LastTaskResult


## -description

Gets the results that were returned the last time the registered task was run.

This property is read-only.

## -parameters

## -remarks

For a task with one action that runs a program, this property is the exit code of that program's process, once the process exits on its own. Exit codes of the processes that it starts aren't recorded. The Task Scheduler also records its own values here, for example:

- <b>SCHED_S_TASK_HAS_NOT_RUN</b> (0x00041303) before the task's first run.
- <b>SCHED_S_TASK_RUNNING</b> (0x00041301) as a possible result while the task runs, not a value guaranteed to remain unchanged throughout the run.
- <b>SCHED_S_TASK_TERMINATED</b> (0x00041306) after the task was ended while it ran, such as with `schtasks /end`.
- An HRESULT if the action couldn't be started, such as 0x80070002 when the program isn't found.

A program can also exit with one of these values, so use the <a href="/windows/desktop/api/taskschd/nf-taskschd-iregisteredtask-get_state">State</a> property to tell whether the task is running. For more about these values, see <a href="/windows/desktop/TaskSchd/task-scheduler-error-and-success-constants">Task Scheduler Error and Success Constants</a>.

## -see-also

<a href="/windows/desktop/api/taskschd/nn-taskschd-iregisteredtask">IRegisteredTask</a>



<a href="/windows/desktop/TaskSchd/task-scheduler-start-page">Task Scheduler</a>