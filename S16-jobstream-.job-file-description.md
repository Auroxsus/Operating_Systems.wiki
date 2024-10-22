
### S16 Jobstream `.job` File Format

A S16 jobstream `.job` file consists of one or more S16 `$JOB` job control language (JCL) statements followed by one `$END` JCL statement. 

For example, here is the `Sample1.job` file:

```
;----------------------------------------------------------
; Demonstrate use of S16OS system service requests for terminal IO
; Sample1.job
;----------------------------------------------------------
$JOB NAME="Sample1" FILE = "Sample1" PRIORITY = 4 ARRIVAL = 300
$END
```
### Key Elements

- **Comment Lines**: Written using the same syntax as S16 assembly language (`;` for comments).
- **$JOB JCL Statement**: Defines the job with several resource settings.
  - `NAME-d "Sample1"`: Sets the job resource name.
  - `FILE "Sample1"`: Specifies the object file for the job.
  - `STACK-size-in-pages`: Defaults to the current configuration setting for `DEFAULT_SSSIZE_IN_PAGES`.
  - `PRIORITY`: Explicitly set to `4`.
  - `ARRIVAL`: Job arrival time set to `300`.

- **$END Statement**: Marks the end of the jobstream..


A `$JOB` JCL statement completely describes a job's set of characteristics as follows:

* **Resource NAME (required)**: 
  - S16OS characterizes each job as a JOBS resource.
  - **Constraint**: Every resource name must be unique.

* **Object FILE name (required)**: 
  - Specifies the object file name.
  - **Constraint**: Only the first name part of the object file is allowed, as `.object` is the only legal file extension.

* **Run-time STACK size measured in pages, SSSize (optional)**: 
  - Defaults to the configuration setting for `DEFAULT_SSSIZE_IN_PAGES` when not specified.
  - **Constraint**: SSSize must be `≥ 1`.

* **PRIORITY (optional)**: 
  - Defaults to `DEFAULT_PRIORITY` when not specified.
  - **Constraint**: Priority must be in the range `[MAXIMUM_PRIORITY, MINIMUM_PRIORITY]`.

* **ARRIVAL time or take-off-job-queue-time (optional)**: 
  - Defaults to `0` when not specified.
  - **Constraint**: Take-off-job-queue-time must be `≥ 0`.

The `$END` JCL statement (required) marks the end of a jobstream file.
