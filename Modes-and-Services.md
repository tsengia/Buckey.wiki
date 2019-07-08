# Modes vs. Services
Services are larger chunks of code that provide a method of getting input or providing output for Buckey.  

Modes are smaller pieces of code that give the user commands to interact with Buckey.   

## Examples
Speech recognition of any kind (pocketsphinx, Google APIs, DNNs) should always be a Service.  
Text to speech of any kind should be a Service.  
A command that lets the user check the weather forecast is a Mode.  
A chunk of code that runs every hour to check the user's email and tell them if something import came should be a Mode.  
Code that provides the means of syncing data with the email server should be a service.  

## Assets and Configuration
There are two top folders in Buckley's running directory, `assets` and `config`. There are two subfolders in each of those directories named `services` and `modes`. The subdirectories inside of those subdirectories store and configuration and asset files for each mode and service respectively.

For example: 
`/opt/buckey/config/modes/core/` Stores the configuration files for the `core` mode.  
`/opt/buckey/assets/services/mimic/` Stores the assets files for the `mimic` service.