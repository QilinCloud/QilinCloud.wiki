# General

Qilin.Cloud have different APIs. They are all using the same base URL:

`api.qilin.cloud`

Outside of this base URL, there are 4 other parameters for the routing:

- stage
- apiName
- version
- endpoint

# Stage

Qilin.Cloud is a continuously improved product. While some stages are public, other are more restricted or even private. To seperate between them, Qilin.Cloud is usings stages:

| name | URL segment | publicity | explanation |
| --- | --- | --- | --- |
| Development | `https://dev.api.qilin.cloud` | no public access | This stage is used for internal development on new features and bugfixing, as well as QC & QA |
| Test | `https://test.api.qilin.cloud` | restricted public access | This stage is used to let choosen alpha/beta user test a new feature / bugfix. This test should never be productive and the user must know, that unexpected problems can occur. If you want to be able to use this stage, please contact us on [(mailto:development@qilin.cloud?subject=[GitHub]%20Registration%20for%20test-stage)](development@qilin.cloud) |
| Productive | `https://api.qilin.cloud` | public access | This stage is used for productive environments |



