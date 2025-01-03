Some tools allows to simulate a smtp server. For example, you can use following docker images:

- [gessnerfl/fake-smtp-server/](https://hub.docker.com/r/gessnerfl/fake-smtp-server/)
- [rnwood/smtp4dev](https://hub.docker.com/r/rnwood/smtp4dev)
- [maildev/maildev](https://hub.docker.com/r/maildev/maildev)

With `fake-smtp-server`, you can use the following command to start a smtp server, and then connect to [http://localhost:5080](http://localhost:5080) to check sent emails:

```
docker run --rm -p 25:5025 -p 5080:5080 gessnerfl/fake-smtp-server
```