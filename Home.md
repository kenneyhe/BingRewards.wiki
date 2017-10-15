### blog 10/14/2017

Docker containers do not like multiprocess. MacOSX, Ubuntu (circle) can run multiprocess pool but not in docker container...
Error is: 

``` bash
bash-4.3# python -m profile  mpmain.py
Traceback (most recent call last):
  File "/usr/local/lib/python2.7/runpy.py", line 174, in _run_module_as_main
    "__main__", fname, loader, pkg_name)
  File "/usr/local/lib/python2.7/runpy.py", line 72, in _run_code
    exec code in run_globals
  File "/usr/local/lib/python2.7/profile.py", line 610, in <module>
    main()
  File "/usr/local/lib/python2.7/profile.py", line 603, in main
    runctx(code, globs, None, options.outfile, options.sort)
  File "/usr/local/lib/python2.7/profile.py", line 77, in runctx
    prof = prof.runctx(statement, globals, locals)
  File "/usr/local/lib/python2.7/profile.py", line 444, in runctx
    exec cmd in globals, locals
  File "mpmain.py", line 114, in <module>
    run(1, "config.xml")
  File "mpmain.py", line 65, in run
    return pool.map(helper, run_list)
  File "/usr/local/lib/python2.7/site-packages/pathos/multiprocessing.py", line 137, in map
    return _pool.map(star(f), zip(*args)) # chunksize
  File "/usr/local/lib/python2.7/site-packages/multiprocess/pool.py", line 251, in map
    return self.map_async(func, iterable, chunksize).get()
  File "/usr/local/lib/python2.7/site-packages/multiprocess/pool.py", line 567, in get
    raise self._value
cPickle.PicklingError: Can't pickle <type 'function'>: attribute lookup __builtin__.function failed
```