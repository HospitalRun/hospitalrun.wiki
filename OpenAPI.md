# Proposals:
> **OpenAPI:** [HospitalRun/hospitalrun#15](https://github.com/HospitalRun/hospitalrun/issues/15)  
> **Isomorphic:** [HospitalRun/hospitalrun#12](https://github.com/HospitalRun/hospitalrun/issues/12)  
> **Server:** [HospitalRun/hospitalrun#13](https://github.com/HospitalRun/hospitalrun/issues/13)  
> **Frontend:** [HospitalRun/hospitalrun#14](https://github.com/HospitalRun/hospitalrun/issues/14)

## Reasoning
Adding a single source of truth(SSOT) for all projects in the HospitalRun Ecosystem. Code generated
[SOLID](https://en.wikipedia.org/wiki/SOLID) Isomorphic interface. 

**S/I** All objects in the database should be represented as some form of base interface  
**O** Any modifications to a required interfaces is considered a breaking change. Must implement the core interface they are interacting with.  
**L** All objects are documents, they should contain the metadata required to coerce types.  
**D** `Document` and `Device` are the core abstraction. A `document` is a record and a `device` contains them. Example substitution: A device can be an API, Frontend, or CouchDB Instance

# OpenAPI Roles

### **OpenAPI Spec: [./spec](https://github.com/HospitalRun/hospitalrun/tree/openapi-generator-%2315/spec)** 
- Defines routes, models and services.

### **Core/Isomorphic:** [./packages/core](https://github.com/HospitalRun/hospitalrun-core/tree/4588fe3ef66be83cd71365b3e57f1df6318dbff4) Template: [./templates/inversify](https://github.com/HospitalRun/hospitalrun/tree/openapi-generator-%2315/templates/inversify)
- Generated cross platform model/service library with additional pouchdb plugins and helpers.  
**Helpful Plugins:** [crypto-pouch](https://github.com/calvinmetcalf/crypto-pouch) & [pouch-box](https://github.com/jo/pouch-box).


### **Server:** [./packages/server](https://github.com/HospitalRun/hospitalrun-server/tree/openapi-swagger-%23155) Template: [./templates/fastify](https://github.com/HospitalRun/hospitalrun/tree/openapi-generator-%2315/templates/fastify)
- If the API receives a database request it should proxy pass to [CouchDB rewrites](https://docs.couchdb.org/en/stable/api/ddoc/rewrites.html) using OpenAPI Extensions for codgen control.  
**Helpful Projects:** [hl7-db](https://github.com/twilson63/hl7-db) & [fastify-reply-from](https://github.com/fastify/fastify-reply-from)

### **Frontend:** [./packages/frontend]() Template: []()
- Application Shell Generation. Use core routes and services to inject a `Store` from a `CoreService` into a generated `Page|Tab` `state`.



# Additional Research:

### CouchDB Design Documents
https://docs.couchdb.org/en/2.1.2/ddocs/ddocs.html
https://docs.couchdb.org/en/stable/api/ddoc/rewrites.html

### OpenAPI Extensions
https://swagger.io/docs/specification/openapi-extensions/

### HL7 OpenAPI
- [OpenAPI FHIR Gist](https://gist.github.com/niquola/b7bce73d581425f147bad4a6f674a363)
- [OpenMRS Swagger Documentation](https://wiki.openmrs.org/display/projects/FHIR+Swagger+Documentation)

### HL7 Field Mappings
- #### HTTP: http://hl7.org/fhir/http.html
- #### Operations: http://hl7.org/fhir/operationslist.html
- #### OperationDefinition: http://hl7.org/fhir/operationdefinition.html
- #### DataTypes: http://hl7.org/fhir/datatypes.html
- #### CompatabilityStatement: http://hl7.org/fhir/capabilitystatement.html

