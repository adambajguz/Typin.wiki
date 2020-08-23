**Typin** uses middleware pipeline to execute commands. By default it consists of `CommandExecution`. `CommandExecution` is always executed at the end of the pipeline, just before `ICliMiddlewareExtensions.PipelineTermination` action.

