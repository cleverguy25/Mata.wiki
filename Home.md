Mata is designed as a simple mapping layer between your IDataRecord (SqlDataReader) and your POCO classes that is very fast.  One of the issues with Micro ORMs that are out there is that they take over how you execute your query test/stored procedure, so if you want to do something off script, you have to break the abstraction.  For example, some don't support async, or there is not capability to easily add Transient retry for unreliable connections.  

This is designed to be used with normal SqlConnection/SqlCommand/SqlDataReader and IDataRecord so that you are in full control, and you can use a framework that most .Net developers know.  The learning curve should be minimal.

TODO: Getting started, full documentation.