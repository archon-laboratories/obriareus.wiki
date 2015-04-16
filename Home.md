#Obriareus
##What is Obriareus?
Obriareus is a lightweight Java framework for the [Multi-Armed Bandit Problem](http://en.wikipedia.org/wiki/Multi-armed_bandit). It is designed to assist in research and testing surrounding this problem in the artificial intelligence community. Obriareus does this by creating an consistant environment with several accuracy checks, while remaining a breeze to develop for.

##What is Obriareus For?
Obriareus is deisgned to do the following:
* Quickly test a variety of algorithms against each other in many situations.
* Allow users to quickly implement new situations to test algorithms.
* Provide an easy to use API for the development of new algorithms.
* Format and graph results for quick analysis of data.

##How Does Obriareus Work?
Obriareus is designed around accurate and consistent testing of algorithm performance while remaining easy to extend. It take in a list of formatted datasets that it is to run, then tests them using our environment. The environment was created to be easy to develop for, where pulling an arm requires a simple `pull` call with the number of the arm to be pulled, and Obriareus will take care of everything on the back end for you, updated the knowledge the algorithm has access to.

#Letter from the Devs:

Hello there, and thanks for using Obriareus! This project was originally built to aid in our research into Multi-Armed Bandit problems. We were disappointed with the utilities we had available to us to test various algorithms, and thought we could do better. We wanted to be able to test against a wide variety of datasets, and quickly switch up the running conditions when conducting research. The end result of this project is Obriareus, named after the [100 armed figure from Greek mythology](http://wikipedia.org/wiki/Hekatonkheires). It was built for the Multi-Armed Bandit problem with Budget Constraints, but we hope to support other variants of the problem as development progresses. We have an open API, so it's easy to add your own algorithms, distributions, and datasets for testing. we're continually trying to make Obriareus better, so you have a suggestion, feel free to let us know! Open an issue or make a pull request, and we'll be sure to look at it. Ultimately, we want Obriareus to be the best utility it can be.

Regards,

Sam Beckmann and Nate Beckemeyer