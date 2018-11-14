# Ideas for temboard

- Read /etc/temboard/conf.d/*.conf
- Log which configuration files are reads.
- Align log message vertically
- Execute functionnal tests daily or more
- Always use `logger = logging.getLogger(__name__)`
- Don't do IO in `temboardui.configuration.Configuration.__init__`
- Localize interface