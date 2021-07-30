* I am running smoke test for pyami on Windows 10.

* I git cloned pyami, set environment variable and then ran following commands and got following results.

* `python examples.py gl`   **no error**

   **


* `python examples.py pd`    **error**
   
   "stat: path should be string, bytes, os.PathLike or integer, not NoneType"

* **Solved above error by editing generic.py line 19  os.stat(path)   with os.stat(str(path))**
  
  **


* Ran again  `python examples.py pd`   
  
* Now error is (Please, find txt logfile here) [logfile](https://drive.google.com/file/d/1gIc_OaOjdjfdfBrjZkUQk4JT_gFUvr2q/view?usp=sharing) 

* I think we need to refer http://net-informations.com/python/err/nonetype.htm     and edit symbol.py  

  **

* Second error:  when I run `pyami --help` it opens PyMol (open source molecular visualization system)



  ![Pymol](https://github.com/sasujadhav1/Files/blob/main/ee.png)
