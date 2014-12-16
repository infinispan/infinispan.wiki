# Stored scripts 
* Store scripts in a dedicated script cache (persistent, secure, etc)
* If the scripting engine supports it, precompile to bytecode to take advantage of HotSpot
* Each script can take multiple named parameters which will appear as bindings (i.e. variables) in the script
* Script bindings include the cacheContainer, cache, scriptingManager, marshaller (if in HotRod)
* A script can optionally return a result
* Scripts can be of various types supported by JSR-223 (Java, Javascript, Scala, etc)

# Remote execution over HotRod
* Add EXEC op
* Input parameters: (name: string, value: byte[])* < marshalled values
* Returns: (byte[])?
* Optional flags to specify execution type (local, distributed, map/reduce)

# Execution manager
* Track when/what/who for tasks that have been executed
* Support aborting running jobs
* Throttling ? (via some executor / thread priority modification)

