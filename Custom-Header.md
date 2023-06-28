# Table of Contents

- [Description](#description)
- [Examples](#examples)
- [Restrictions](#restrictions)

***

# Description
When you create a connector, you can submit you own, custom headers in each request to Qilin.Cloud API.
Typically, these will help you and us, if problems occur to quickly find the right spot and the right solution.

💡 Right now these custom header are only searchable by our internall staff and the API management, but we are working on a solution,
to let you search for them on your own (e.g. as an endpoint in Qilin.Cloud Platform API).


# Examples
Here are some examples of what we have learned, that helped a lot:

_(customer = the customer that uses your connector)_

- customer identifier 
- version of your connector (maybe with buildnumber)
- productionmode (dev, stage1, stage2, qc, alpha, beta, productive, deprecated, obsolete, ...)
- date and time when your customer has updatet the connector (especially when the connector does not run on your infrastructure)
- username within customer company who has updated the connector
- version of application (database, storage, ...) that your connector connects to
- ...

# Restrictions
⚠️ Please make sure, that you do not overwrite already predefined header keys like "x-request-id", "x-correlation-id", "x-processing-speed", "x-api-key", "bearer", "deprecation", "sunset", ....
They are already reserved for special functionality / usage.