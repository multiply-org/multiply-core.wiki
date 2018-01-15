# Who are our users?
* Most users are "end users", although a couple want details on pre-processing. The latter might be done on a one to one basis
* We want show the end-results from the platform, demonstrating it over a couple of test sites, where all data is gathered and pre-processed previous to the workshop
* Our aim is to show the choices you can make as a user (eg how you process the data, SAR, optical, both?, choice of priors, etc)

# RT models
* **Optical**: PROSAIL
* **SAR**:  WCM + Oh model (possibly)

# Infrastructure

One issue is how is the platform going to be deployed for the demo. Installing it on people's laptops is unlikely to work, as we'd need to cope with different OS and OS versions, as well as the limitations of the actual laptops in terms of storage and processing power. A better option would be to have this hosted on some cloud provider (commercial or otherwise), and to access it from a browser using e.g. Jupyter notebooks (see an [earlier example running the earlier version of EO-LDAS](http://35.187.13.219:8000)). This simplifies things as all the data, code and so on are stored and managed in one single place. **However** this needs someone in charge of managing and setting everything up (and possibly paying for cloud services from Google or Amazon).

Proposed Setup:
* Hosting: 1) Run locally (see above), 2) Run cloud (who is going to pay?)
* Participants: 30 people: 10 groups of three.
* Virtual 'Machine' :-> Docker (available for Linux, also for  'Windows and Mac').  (graps updated version of the github on launch). 
* Interfacing: 1) Standalone (electron) program with user-interface (not for the workshop), and 2) Jupiter Notebook (locally, or connect to cloud port). For individual case studies, 3) Command line interface. For interactive demonstration. (for higher API functionality with interface to config-file).

# Test sites

* **Munich** Agricultural area (growing season March up to September 2017)
* **Barrax** Agricultural area (growing season May until September/October)

Later on, add some national park in East Africa (?)

# Work groups for next days

* Optical high resolution pre-processing: Feng, Tonio
* SAR pre-processing: Thomas W. Tonio
* Prior: Joris, Thomas R. (Jose if questions)
* Inference Engine
  - SAR RT model: Thomas W. Nicola, Jose
  - state propagation: Jose, Nicola, Tonio
  - bug fixing: Jose, Tonio

* Orchestrator: Tonio, ???







