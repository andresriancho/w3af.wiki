## Profiling CPU usage

### Installing requirements

```bash
sudo pip install yappi --upgrade
sudo pip install RunSnakeRun --upgrade
```

### Running w3af
```bash
W3AF_PROFILING=1 ./w3af_console -s scripts/test.w3af
```

### Analysis
```bash
runsnake /tmp/yappi-w3af.profile
```