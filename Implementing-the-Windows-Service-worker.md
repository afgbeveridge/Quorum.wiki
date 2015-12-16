### Overview
When a quorum member is elected the master, it will create a TPL task that handles the execution of a instance of a type implementing the interface _IMasterWorkAdapter_. For convenience, an abstract base implementation is provided, _BaseMasterWorkAdapter_.

### Method Work()
This method is called to indicate that the next unit of work (whatever that might be) should be executed. 

Key points:
* Implementations should not be long running
* Care must be taken not to propagate exceptions up through the base type. That is, all exceptions must be handled by the implementation of Work(). 
* To inform the base type that the worker adapter should not be considered viable is achieved by returning WorkResult.Conclude 
* To inform the base type that the worker adapter is viable and should continue executing is achieved by returning WorkResult.KeepWorking
* Calling the WorkUnitExecuted() increments the number of work units the worker adapter has executed. This is used by the Control Centre for display purposes

### Method Stopping()
This method is called to indicate that the worker adapter should clean up and prepare to be retired. 

Key points:
* Implementations should not be long running
* Care must be taken not to propagate exceptions up through the base type. That is, all exceptions must be handled by the implementation of Stopping(). 

### Method Stopped()
This method is called to indicate that the worker adapter is now at a stop. 

Key points:
* Implementations should not be long running
* Care must be taken not to propagate exceptions up through the base type. That is, all exceptions must be handled by the implementation of Stopped().
* Stopped is a semantic nicety - it is not expected to do much more than perhaps log an exit message
 
### Example (non utility) class provided

 `   public class WorkerAdapter : BaseMasterWorkAdapter {`

        /// <summary>
        /// When invoked, the receiver should execute a unit of work.
        /// </summary>
        /// <returns>false if the receiver indicates it has a fault and cannot continue</returns>
        protected override async Task<bool> Work() {
            await Task.Delay(10);
            WorkUnitExecuted();
            return WorkResult.KeepWorking;
        }

        /// <summary>
        /// Invoked when the receivers containing state machine is stopping, allowing the execution of clean up tasks.
        /// </summary>
        /// <returns>An awaitable task with no result</returns>
        protected override async Task Stopping() {
            LogFacade.Instance.LogInfo("Stopping...");
            await Task.Delay(10);
        }

        /// <summary>
        /// Invoked when the receiver is considered stopped
        /// </summary>
        protected override void Stopped() {
            LogFacade.Instance.LogInfo("Stopped.");
        }

    }`