
 `   public class WorkerAdapter : BaseMasterWorkAdapter {`

        /// <summary>
        /// When invoked, the receiver should execute a unit of work.
        /// </summary>
        /// <returns>false if the receiver indicates it has a fault and cannot continue</returns>
        protected override async Task<bool> Work() {
            await Task.Delay(10);
            WorkUnitExecuted();
            return ContinueExecuting;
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