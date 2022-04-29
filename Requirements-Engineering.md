## Introduction
The purpose of this document is to give the respective reader an overview of the general idea and implementation of the momunTUM mobile application and how it is built. 

**MomunTUM** is a cross-platform mobile application for collecting and monitoring intervention studies.

It supports:

* A diverse range of elements, including slider, text input, date/time, audio, video, image, and more, with support for branching logic.
* Flexible module scheduling, to deliver surveys and/or interventions to participants at random or fixed intervals.
* Participant randomisation into distinct conditions with different modules and scheduling.
* Study registration via scanning a QR code or directly entering protocol URL.
* Dynamic feedback charts to track participant progress on specific variables.
* Distributed architecture, such that study protocols and data can be stored on your own server.

#### Technologies used for implementation:
* [Ionic](https://ionicframework.com/) - Cross-platform mobile app development
* [node.js](https://nodejs.org/en/) - Cross-platform JavaScript run-time environment
* [Chart.js](Chart.js) - Open source HTML5 charts

### Requirements Analysis
#### User requirements
> * A user of this application must be a student/subject.
> * If not registered, a student/subject must register in the mobile app.
> * A student/subject registered and logged-in will view and complete studies.
> * A student/subject will have the option to see draft studies that they did not submit yet. 
> * A student/subject will have access to see already submitted studies.
> * A student/subject will have access to see already submitted studies.


#### System requirements
> * A user must be able to register.
> * After registering or logging in, a student/subject can view new and upcoming studies or already submitted/ongoing studies.
> * A student/subject has the option to logout.
> * A student/subject can choose notification preferences. 

## Usecase Diagram
[![usecase-tum.png](https://i.postimg.cc/9fMgNPDh/usecase-tum.png)](https://postimg.cc/w1Ck1m5f)

### Class Diagrams

### Sequence Diagrams

### Bibliography
> Shatte, A. B. R., & Teague, S. J. (2020). schema: An open-source, distributed mobile platform for deploying mHealth research tools and interventions. BMC Medical Research Methodology, 20(1), 1-12. Retrieved from [https://bmcmedresmethodol.biomedcentral.com/articles/10.1186/s12874-020-00973-5](https://bmcmedresmethodol.biomedcentral.com/articles/10.1186/s12874-020-00973-5)

> Shatte, A. B. R., & Teague, S. J. (2019, June 12). schema (Version 1.0). Zenodo. http://doi.org/10.5281/zenodo.3243918

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3243918.svg)](https://doi.org/10.5281/zenodo.3243918)


