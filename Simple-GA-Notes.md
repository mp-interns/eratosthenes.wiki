

---

### Simple GA code modifications

This is a list of (somewhat ongoing) changes we have had to make to Anubhav's "simple_ga.py" code to get it running properly on python 2.7.5 (without a virtualenv that considers the changes Donny made!). This wiki section is simply a reference and the changes should NOT be made if a virtualenv is established using <a href="https://github.com/mp-interns/ga_optimization_ternary">these</a> steps.

##### General
- Get pymatgen
- Get pyevolve
- Get mongo(db)
- Get pymongo

##### _initialize_db.py_
- Change local path to wherever _ivano_perovskite_data_ is; lines 40, 95
- Switch all instances of pymongo.Connection() to pymongo.MongoClient(); line 20
- Run

##### _simple_ga.py_
- Change all instances of ga_optimization_ternary.<...> to just <...>; line 16 and onward
- Change the ga.evolve(arg1, arg2) to only have ga.evolve(arg1); line 218

##### _database.py_
- Change the localhost connection from 12345 to 27017; line 41
- Switch all instances of pymongo.Connection() to pymongo.MongoClient(); lines 41 and 59

#### Current errors
- <s>AttributeError: 'module' object has no attribute 'connection'</s>
- TypeError: evolve() got an unexpected keyword argument 'initial_list'
- AttributeError: 'NoneType' object has no attribute 'crossover'

#### Anubhav's Changes
https://github.com/perone/Pyevolve/compare/master...computron:master


---
### Algorithm Outline

This is just a simple outline of the path taken/functions called by the algorithm when executed.

in simple_ga.py unless otherwise specified

    1. define functions in simple_ga
    2. main_loop_exclusions()
    3. process_parallel(all_ps, ncores)
    4. map process_parameterset on all_ps
       a. IntitializationDB() (database.py)
       b. iterates over NUM_ITERATIONS, checking Stats_Database and adding to raw stats (simple_ga.py talking to database.py)
    5. run_simulation (each iteration^)
       a. prep FitnessEvaluator (fe)
       b. set crossover, mutator, evaluator, initializator
       c. set selector, termination criteria, pop size, generations with GSimpleGA from pyevolve
    6. evolve() (pyevolve — GSimpleGA.py)
       a. loop over evolutionary algorithm



### Github workflow

This is a temporary command set that I'm posting (mostly for my own reference), as I am still learning Github. It looks terrible, sorry. 

```
  500  mv ga_ex.py powder_ex.py 
  501  ls
  502  cd Desktop/
  503  ls
  504  ls
  505  cd mp
  506  ls
  507  cd evolve/
  508  c
  509  ls
  510  cd ..
  511  ls
  512  rm git_instr.py 
  513  ls
  514  pwd
  515  git clone git@github.com:HGeerlings/eratosthenes.git
  516  c
  517  ls -al ~/.ssh
  518  ssh-keygen -t rsa -b 4096 -C "henrygeerlings@gmail.com"
  519  eval "$(ssh-agent -s)"
  520  ssh-add ~/.ssh/id_rsa
  521  pbcopy < ~/.ssh/id_rsa.pub
  522  git clone git@github.com:HGeerlings/eratosthenes.git
  523  c
  524  ls
  525  pwd
  526  git remote -v
  527  cd eratosthenes/
  528  git remote -v
  529  git remote add upstream git@github.com:mp-interns/eratosthenes.git
  530  git remote -v
  531  ls
  532  cd ..
  533  ls
  534  cd ga/
  535  ls
  536  cp ga1_draft.py ../eratosthenes/
  537  cd ../eratosthenes/
  538  ls
  539  c
  540  ls
  541  vi ga1_draft.py 
  542  git status
  543  cat ga1_draft.py 
  544  c
  545  git add ga1_draft.py 
  546  git status
  547  git commit -m "added ga scaffold"
  548  git
  549  git revert help
  550  git help revert
  551  git help reset
  552  git reset --hard HEAD~1
  553  git log
  554  git status
  555  git checkout -b
  556  git checkout -b add_ga
  557  ls
  558  cd ..
  559  ls
  560  cp ./ga/ga1_draft.py ./eratosthenes/
  561  cd eratosthenes/
  562  ls
  563  more ga1_draft.py 
  564  vi ga1_draft.py 
  565  c
  566  ls
  567  gat ga1_draft.py 
  568  cat ga1_draft.py 
  569  git add ga1_draft.py 
  570  status
  571  git status
  572  git commit -m "added ga scaffold"
  573  git status
  574  git push
  575  git status
  576  git config --global push.default simple
  577  git push
  578  git push --set-upstream origin add_ga
  579  git checkout master
  580  git branch
  581  git branch -D add_ga
  582  git pull
  583  git fetch upstream
  584  git merge upstream/master
  585  git log
  586  git push 
  587  history
```