<img src="doc/images/logotk.png" width="200"/>

Designed to be an open source, cross platform lua runtime environment for construction of scalable web applications

#### Goals
1. IO event driven (async) processing
2. lua (4GL) for development
3. Multi threaded, with co-operative multitasking (switch task upon IO event)
4. Usage of co-routines to achieve flowing code, i.e. no need for callbacks or promises

#### Inspired by
Node.js, golang


![alt text][overview]

## Modules
### evpoco
[Platform for runnning of lua code in asynchronous and event driven manner](https://github.com/Tekenlight/evpoco/wiki)
### service_utils
[Framework which provides a layer of stubs and utilities to facilitate classes implimented in lua be exposed as REST API ](https://github.com/Tekenlight/service_utils/wiki)
### efio
[Event driven file io, sync artifacts and lockfree datastructures](https://github.com/Tekenlight/efio/wiki)
### Customised luaffifb
[Framework for calling C function and manipulating C types from lua](https://github.com/Tekenlight/luaffifb/wiki)
### lua_schema
[XSD schema processor for lua](https://github.com/Tekenlight/lua_schema/wiki)

## Dependencies
* [Customised date](https://github.com/Tekenlight/date)
* [Customised lbc-101](https://github.com/Tekenlight/lbc-101)
* [Customised libxml2](https://github.com/Tekenlight/libxml2)
* [luaposix](https://github.com/Tekenlight/luaposix)
* [Penlight](https://github.com/Tekenlight/Penlight)
* [lua-cjson](https://github.com/Tekenlight/lua-cjson)


[overview]: doc/images/evlua_overview.png "Overview"

