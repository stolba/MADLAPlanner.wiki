The MADLA (Multi-Agent Distributed/Local Asynchronous) Planner is a domain-independent planner for solving deterministic cooperative multi-agent (aka MA-STRIPS) planning problems.

### Cite as:
> M Štolba, A Komenda. "The MADLA planner: Multi-agent planning by combination of distributed and local heuristic search",Artificial Intelligence, Vol. 252, Pages 175-210, 2017
> [paper as PDF](https://www.sciencedirect.com/science/article/pii/S0004370217301042)

The planner has participated in the [CoDMAP competition](http://agents.fel.cvut.cz/codmap/results/)

### The planner takes as input 
* a) PDDL (description of the domain+problem) + ADDL (descritpion of the agents), in which case it first performs multi-agent partitioning according to MA-STRIPS rules
* b) unfactored MA-PDDL 

The main principle used is multi-agent heuristic state-space search aka MAFS/MAD-A* (not optimal in our case)

The planner can run in various configurations consisting of
* configuration name - see below
* recursion limit - limits recursion computation for various heuristics, thus switching between distributed, projected and in-between heuristics

* add 0 ... projected additive heuristic
* add-sync -1 ... distributed additive heuristic (Štolba&Komenda, 2014)
* max 0 ... projected heuristic
* max-sync -1 ... distributed max heuristic (Štolba&Komenda, 2014)
* FF 0 ... projected FF heuristic
* rdFF-sync -1 ... distributed FF heuristic (Štolba&Komenda, 2014)
* saFF-sync -1 ... distributed FF heuristic
* PPsaFF-sync -1 ... privacy-preserving distributed heuristic (Štolba&Komenda, 2017)
* PPsaFF-glcl -1 ... Distributed/Local Asynchronous search using both projected and distributed FF heuristic (Štolba&Komenda, 2017)

### Other relevant papers:
1. [ Relaxation heuristics for multiagent planning](http://www.aaai.org/ocs/index.php/ICAPS/ICAPS14/paper/view/7930)
 M Štolba, A Komenda
 24th International Conference on Automated Planning and Scheduling (ICAPS), 2014
 	
2. Fast-Forward Heuristic for Multiagent Planning
 M Štolba, A Komenda
 Distributed and Multi-agent Planning (DMAP) Workshop of 23rd International ...
	

