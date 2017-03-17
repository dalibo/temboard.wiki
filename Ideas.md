# Ideas for temboard

- Read /etc/temboard/conf.d/*.conf
- Log which configuration files are reads.
- Align log message vertically
- Build debian package for each merge in master
- Build rpm for each merge in master
- Build docker image for UI
- Write unit tests; run them on each commit for each PR
- Execute functionnal tests daily or more
- Always use `logger = logging.getLogger(__name__)`
- Don't do IO in `temboardui.configuration.Configuraition.__init__`
- Localize interface