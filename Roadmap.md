Welcome to the SquirrelServersManager wiki!

# Roadmap has been moved to https://github.com/orgs/SquirrelCorporation/projects/2/
The following items will be migrated there

### BUGS/CHORES
- [ ] Dont send Vault enc for Device Auth, manage empty fields
- [ ] Complete express valdiation for Device Auth
- [ ] Implement Strict host validation option
- [X] Implement and test SSH Key based connection
- [ ] SPlit install agent, move code to playbook
- [ ] When adding a device (agent) check first if IP exists, dont let mongo throw exception
- [X] Regexp front end for IP
- [X] Fix CPU logo
- [X] Inventory is not yet protected end point
- [X] Use pro form list/form list feature of AntD
- [ ] Fix query filter problems in some pages
- [ ] Use API key auth for agents

### Short term
- [X] [FEAT] Show list of services (docker running) on each servers
- [ ] List, create and deploy services

- [ ] Auto notifications when updated of service is available
- [ ] [CHORE] Optimize front end code for "Devices" 
- [ ] [TEST] Mock test for backend db queries
- [ ] [CHORE] Optimise + more robust TerminalModal in client
- [ ] [FEAT] Simple automation by "croning" a playbook

### Medium term
- [ ] [FEAT] Study implementation of Prometheus to replace in house metrics
- [ ] [FEAT] Study implementation of SSO
- [ ] [FEAT] Multiple users support, with roles
- [X] [FEAT] Study conversion to JWT auth
- [ ] [FEAT] Update notification of SSM
- [ ] [FEAT] SSH web terminal directly in client, "à la" HomeAssistant
- [ ] [FEAT] Home assistant integration
- [ ] [FEAT] Alerting system