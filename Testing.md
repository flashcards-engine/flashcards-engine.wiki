Will need to perform test driven development, which is a best practice of CI.
Speed is an important concern in CI, so it's crucial that the test suite is performant or able to be run in parallel.

### Unit Testing
**Preload (preload)**
* Preload script configuration files; preload script (ipc, preload.ts)

**Renderer (app)**
* Renderer process configuration files (configuration, ipc)
* DAO classes
* Service layer classes
* Controllers
* Utils

**Common (common)**
* Utils

**UI (html)**
* Snapshot testing with ChromeDriver (Jest or Playwright?)

### Integration Testing
_TBD_


### Testing Needs
**Need to run unit tests in these places:**
* Developer machines
* CI/CD

**Need to run integration tests in these places:**
_TBD_