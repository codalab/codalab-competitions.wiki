## GPU problems

Sometimes it can happen that a participant submission exhausts available shared memory, the following commands added to the worker fixed the memory problems:

```python
# Set shared memory
'--shm-size=8G',
# Set IPC
'--ipc=host',
```