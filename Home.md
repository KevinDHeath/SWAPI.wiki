# Welcome to the SWAPI for C# Project
This wraps the [RESTish API](https://becdetat.com/restish-services-using-http-verbs) calls and provides C# entity
classes that can be consumed by a custom Application. Examples of how to use it are also provided.

## Getting Started
It is based on <a href="https://github.com/M-Yankov/SWapi-CSharp/blob/master/LICENSE" target="_blank" rel="noopener noreferrer">SWapi-CSharp</a>
with the following changes:
<ul><li><p>Upgraded from .Net Framework 4.5 to .NET 7</p></li>
  <li><p>Removed the dependency on the Newtonsoft.Json NuGet package and replaced it with System.Text.Json</p></li>
  <li><p>Replaced the use of WebRequest <em>(which was deprecated in .NET 6)</em> with HttpClient.</p></li>
  <li><p>Removed the sample JSON files in the Example project and replaced them with a full set of SWAPI data files.</p></li>
</ul>

## See Also
<a href="https://swapi.dev/" target="_blank" rel="noopener noreferrer">SWAPI - The Star Wars API</a>  
<a href="https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/how-to" target="_blank" rel="noopener noreferrer">How to serialize and deserialize JSON in .NET</a>  
<a href="https://learn.microsoft.com/en-us/dotnet/core/compatibility/networking/6.0/webrequest-deprecated" target="_blank" rel="noopener noreferrer">WebRequest, WebClient, and ServicePoint are obsolete</a>  
<a href="https://learn.microsoft.com/en-us/dotnet/fundamentals/networking/http/httpclient-guidelines" target="_blank" rel="noopener noreferrer">Guidelines for using HttpClient</a>  
