# API Reference

Complete class reference for the Razy Framework. Click any class to view detailed documentation with method signatures, usage examples, and scenarios.

## Core (Internal) Internal

These classes are internal framework components. They are not typically used directly by module developers.

Application

Framework boot and request lifecycle manager

Distributor

Site distributor loader and module coordinator

Module

Module lifecycle and dependency resolver

Domain

Domain matching and routing bridge (7 methods: construct, getAlias, getDomainName, matchQuery, autoload, getDistributor, dispose)

Error

Error handling and display (Show404, ShowError)

PackageManager

Package dependency resolution

## Module Development

[[Controller|Controller]]

Module controller with 13 lifecycle hooks and utility methods

[[Agent|Agent]]

Route/event/API registration in `__onInit`

[[ModuleInfo|ModuleInfo]]

Read-only module metadata (16 methods)

## Data & Storage

[[Database|Database]]

Multi-driver database with Statement builder, WhereSyntax, TableJoinSyntax

[[Collection|Collection]]

Enhanced ArrayObject with dot-path access

[[Configuration|Configuration]]

Auto-loading config files (.php/.json/.ini/.yaml)

[[HashMap|HashMap]]

Hash-indexed object registry (ArrayAccess/Iterator/Countable)

[[YAML|YAML]]

YAML parser and dumper (4 static methods)

## Rendering

[[Template-Engine|Template]]

Template engine with blocks, function tags, modifiers, Entity system

[[DOM-Builder|DOM]]

Programmatic HTML builder

## IO & Communication

[[XHR|XHR]]

JSON API response builder with CORS

[[SSE|SSE]]

Server-Sent Events streaming and proxying

[[Mailer|Mailer]]

SMTP email with TLS/SSL, async sending

[[SimplifiedMessage|SimplifiedMessage]]

STOMP-like message protocol

[[FileReader|FileReader]]

Sequential multi-file line reader

## Security

[[Crypt|Crypt]]

AES-256-CBC encryption (2 static methods)

## Advanced

[[Thread-ThreadManager|ThreadManager]]

Concurrent process execution with queue

[[Thread-ThreadManager|Thread]]

Individual thread state machine

[[Simple-Syntax|SimpleSyntax]]

Query DSL parser (ParseSyntax, ParseParens)

[[Repository-Publishing|RepoInstaller]]

GitHub repository module installer

[[Repository-Publishing|RepositoryManager]]

Repository index generator

## Database Sub-classes

Statement

Fluent SQL query builder

Query

Result set iterator

Table

Schema definition and ALTER

Column

Column type definition

WhereSyntax

WHERE clause DSL parser

TableJoinSyntax

JOIN clause DSL parser

Driver

Abstract database driver

## Template Sub-classes

Source

Parsed template source

Block

Template block definition

Entity

Block instance with data binding

[[CLI-Commands|← PreviousCLI Commands]]
[[ModuleInfo|Next →ModuleInfo]]
