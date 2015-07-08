## SDC-Docker

### Switching TLS on/off in sdc-docker 

Use `sapiadm` to update the docker service metadata like following:
```
[root@headnode (coal) ~]# sapiadm update $(sdc-sapi /services?name=docker | json -Ha uuid) metadata.USE_TLS=false
```
(this particular example _disables_ use of TLS).

Then update the port used by your docker client so that it connects to the right TCP port: 2375 if TLS is disabled, 2376 if TLS is enabled. For instance:
```
export DOCKER_HOST=tcp://10.88.88.6:2375
```
if TLS is disabled.

Do not forget to check any alias you may have setup in your current shell for docker with `alias | grep docker`, and make sure the `--tls` option is passed or not depending on the desired setup.

## Troubleshooting

### Global zone

In the global zone: `sdc-healthcheck` will show the state of each service.
`svcs -Zx` will do the same.

### Docker zone

`sdc-dockeradm` will display a list of available commands. For instance `sdc-dockeradm tail` tails the logs of the docker service.
