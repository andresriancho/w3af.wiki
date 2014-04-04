## Profiling w3af

```bash
sudo pip install yappi --upgrade
```

```python
import yappi
yappi.start()
main()
yappi.get_func_stats().save('/tmp/yappi-w3af.profile', type="pstat")
```

## Profiling analysis
```bash
sudo pip install RunSnakeRun --upgrade
python runsnake.py /tmp/yappi-w3af.profile
```