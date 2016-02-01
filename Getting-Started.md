Mata is designed as a simple mapping layer between your IDataRecord (SqlDataReader or other provider) and your POCO classes that is very fast, or from your POCO to a set of command parameters.  

One of the issues with Micro ORMs that are out there is that they take over how you execute your query test/stored procedure, so if you want to do something off script, you have to break the abstraction.  For example, some don't support async, or there is not capability to easily add Transient retry for unreliable connections.  Or if you have to do something the other framework doesn't support, you cannot because you are abstracted away.

This is designed to be used with normal DbConnection/DbCommand/DbDataReader and IDataRecord so that you are in full control, and you can use a framework that most .Net developers know.  The learning curve should be minimal.

## Getting started

### Installation

Mata is on nuget:

[https://github.com/cleverguy25/Mata](https://github.com/cleverguy25/Mata)

    Install-Package Mata -Pre 

### Basic Usage

Full documentation is at [our wiki](https://github.com/cleverguy25/Mata/wiki)

#### Setup map definition

    public class FooModel
    {
        public int Id { get; set; }

        public string Name { get; set; }
    }

    var mapDefinition = new MapDefinition<FooModel>();
    mapDefinition.MapType() // Accept default mappings (meaning DB column names )
    // See full documentation for more examples on explicit mapping

#### Basic DbDataReader to POCO

Then once you have executed your reader and have your reader:
    
    var map = CreateMap(reader, mapDefinition);

    var list = new List<T>();
    while (await reader.ReadAsync())
    {
        var item = LoadItem(reader, map);
        list.Add(item);
    }

    return list;   

Or just use our helper method:

    return await reader.LoadListAsync(mapDefinition);

#### Poco to DbCommand Parameters

First initialize your command setting command text, command type, whatever you want.  Then to map parameters:

    // model is of type FooModel
    command.LoadParameters(model);
