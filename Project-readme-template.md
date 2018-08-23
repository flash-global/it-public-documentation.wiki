
# Project README template specification


####  Conventions

>The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in RFC 2119 [RFC2119](https://www.ietf.org/rfc/rfc2119.txt).


## Introduction

Each project **MUST** have a README.

It **MUST** reference the [standard FEI setup](Standard%20FEI%20SETUP.md) when applicable.
If it is, it **MUST** declare and describe all elements diverging from  the *standard FEI setup*, other elements are assumed identical.

The README **SHOULD** be written in English. French is the only acceptable fallback.

The README **SHOULD** be written in Markdown markup language, and **MAY** incorporate [github flavored markdown](https://guides.github.com/features/mastering-markdown/)


## Document Structure

The README **MUST** contain those members:

 - `Developer environment installation`
 - `Environment configuration information`

The lack of these parts renders the project unmaintainable.

The README **MAY** contain those members:

 - `Links summary`
 - `Purpose(s)`
 - `Reference persons`
 - `Documentation`
 - `Known issues`

The README **MAY** be prefixed with badges linking to builds, frameworks etc...


### Developer environment installation
**SHOULD** list:
 - prerequisites
 - step-by-step installation

**SHOULD** document any not-so-obvious elements.
> example : distinct hosts parameters for referencing the same application / docker container.


### Purpose

The purpose(s) of the project.

The project **SHOULD NOT** have multiple purposes.


### Reference persons

The project **MAY** have referent Product Owner(s) and Developer(s).


### Environment configuration information

Makes the project maintainable. Intended for ops to properly configure environments, be it dockers or actual servers.

It **MAY** list:
   - web-services
     > example: Filer, Logger
   - persistence systems 
     > example: fees split database, NAS ...
   - language version if atypical
     > example: PHP-7.2
   - extensions :
     > example: ext-curl as php-curl (for any HTTP client)
   - packages: 
     > example: "convert" on invoicing. Give the actual package name, like for extensions.
   - location of configuration and how it is dealt with.

It **MAY** include a link to the ansible playbook.


### Documentation

The project **SHOULD** have a documentation.

The project **MAY** have examples.

The documentation **SHOULD** be in the /doc(umentation)s folder, at the root of the project and in [it-documentation](https://github.com/flash-global/it-documentation)

Documentations **SHOULD** be linked explicitly.


### Known issues

Known issues **SHOULD** be declared in the readme itself or as issues on the repository in github.
