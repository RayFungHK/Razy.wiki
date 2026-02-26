# Learning Roadmap



A structured path from zero to production. Pick the track that matches your available time — each level builds on the one before it.



---



## ⏱️ 30-Minute Quick Start



> **Goal:** Run a working Razy module locally and understand the core loop.



| Step | What You Do | What You Learn |

|------|-------------|----------------|

| 1 | [Install Razy](Installation) | Composer setup, `Razy.phar build` |

| 2 | Copy the [Hello World demo](../demo_modules/demo/hello_world/) | 4-file minimal module anatomy |

| 3 | `php Razy.phar runapp` → `run /hello_world/` | Interactive shell, route execution |

| 4 | Read each file's comments | `module.php` → `package.php` → controller — handler |



**After 30 minutes you know:**

- What a module, controller, and route handler are

- How to run a route in the interactive shell

- The minimum file structure every module needs



👉 **Next:** Follow the [Getting Started Tutorial](Getting-Started-Tutorial) to build a module from scratch.



---



## ?→?1-Day Hands-On



> **Goal:** Build a multi-page app with templates, a JSON API, and event communication.



### Morning — Core Module Development (3 h)



| # | Topic | Read | Practice |

|---|-------|------|----------|

| 1 | [Tutorial](Getting-Started-Tutorial) | Full walkthrough | Build the `app/hello` module with 3 routes |

| 2 | [Module Structure](Module-Structure) | File/directory conventions | Rename files, break things, fix them |

| 3 | [Routing](Routing) | `addRoute`, `addLazyRoute`, patterns | Add `(:d)`, `(:a)`, optional segments |

| 4 | [Controller](Controller) | Lifecycle hooks, `$this` context | Add `__onReady`, try `$this->getModuleInfo()` |



### Afternoon — Templates & APIs (3 h)



| # | Topic | Read | Practice |

|---|-------|------|----------|

| 5 | [Template Engine](Template-Engine) | Variables, blocks, modifiers | Build a layout with `WRAPPER` block |

| 6 | [Cross-Module API](Cross-Module-API) | Provider / Consumer pattern | Create a second module that calls the first |

| 7 | [Event System](Event-System) | `trigger()` / `listen()` | Fire an event from module A, catch it in module B |

| 8 | [CLI Commands](CLI-Commands) | `runapp`, `scaffold`, `validate` | Scaffold a new module with `php Razy.phar scaffold` |



**After 1 day you know:**

- How to create modules from scratch (or scaffold them)

- Template variables, blocks, and the `WRAPPER` pattern

- Cross-module communication via API and events

- All the core CLI commands



👉 **Next:** Pick a track below based on your project's needs.



---



## 🏆 1-Week Mastery



> **Goal:** Be productive in all major framework subsystems.



### Day 2-3 — Data Layer



| Topic | What You'll Build |

|-------|--------------------|

| [Database](Database) | Connect to MySQL/PostgreSQL/SQLite, run queries |

| [ORM](ORM) | Define entities, relationships, eager loading |

| [Collection](Collection) | Filter, map, reduce with dot-notation selectors |

| [Cache](Cache) | PSR-16 cache with TTL and namespaces |

| [YAML](YAML) | Parse config files, dump structured data |



### Day 4 — Security & Auth



| Topic | What You'll Build |

|-------|--------------------|

| [Session](Session) | Secure session handling |

| [CSRF Protection](CSRF) | Form token validation |

| [Auth Manager & Gate](AuthManager) | Role-based access control |

| [Crypt](Crypt) | Encryption, hashing, signing |

| [OAuth2](OAuth2) | Third-party login integration |



### Day 5 — IO & Real-time



| Topic | What You'll Build |

|-------|--------------------|

| [HTTP Client](HttpClient) | Outbound requests, API consumption |

| [XHR](XHR) | JSON API responses with proper headers |

| [SSE](SSE) | Server-Sent Events for live updates |

| [WebSocket](WebSocket) | Full-duplex real-time communication |

| [Mailer](Mailer) | SMTP email with HTML templates |



### Day 6 — Architecture & Patterns



| Topic | What You'll Build |

|-------|--------------------|

| [Middleware](Middleware) | Request/response pipeline |

| [Pipeline](Pipeline) | Stage-based data processing |

| [Plugin System](Plugin-System) | Custom Template/Collection plugins |

| [DI Container](Container) | Auto-wired services, interface binding |

| [Validation](Validation) | Input validation rules and messages |



### Day 7 — Deployment & Operations



| Topic | What You'll Build |

|-------|--------------------|

| [Sites Configuration](Sites-Configuration) | Multi-domain setup |

| [Packaging & Distribution](Packaging-Distribution) | Bundle modules as `.razy` packages |

| [Repository & Publishing](Repository-Publishing) | Publish to a module repository |

| [Caddy Worker Mode](Caddy-Worker-Mode) | Production-grade persistent worker |

| [Testing](Testing) | PHPUnit integration, test conventions |



**After 1 week you can:**

- Build full-stack applications with database, auth, and templates

- Set up real-time features (SSE, WebSocket)

- Deploy to production with Caddy worker mode

- Package and distribute your modules



---



## Quick Reference Card



| I want to…| Start with |

|-------------|-----------|

| Just see it work | [Hello World demo](../demo_modules/demo/hello_world/) |

| Build my first module | [Tutorial](Getting-Started-Tutorial) |

| Understand the file layout | [Module Structure](Module-Structure) |

| Add URL routes | [Routing](Routing) |

| Render HTML pages | [Template Engine](Template-Engine) |

| Build a JSON API | [XHR](XHR) + [Cross-Module API](Cross-Module-API) |

| Store data in a database | [Database](Database), [ORM](ORM) |

| Add user login | [Session](Session), [Auth Manager](AuthManager) |

| Send real-time updates | [SSE](SSE) or [WebSocket](WebSocket) |

| Deploy to production | [Sites Configuration](Sites-Configuration), [Caddy Worker](Caddy-Worker-Mode) |

| Generate a module skeleton | [CLI Commands](CLI-Commands) (`scaffold`) |



---



[[🏠 Home|Home]] | [[Next → Installation|Installation]]

