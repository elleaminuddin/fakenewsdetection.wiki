Welcome to the fakenewsdetection wiki!

# A. Defining the Project

## Project Summary

**Customer: Astro AWANI Network Sdn. Bhd** 

**Project name: Fake News Detection**

**Team Members:**

  _1. Elle Aliz Binti Aminuddin_

  _2. Thitthima A/P Wat_

  _3. Gion Min Ming_

  _4. Amirah Nabilah Binti Ahmad Nazari_

**Objectives:**

  _1.  To create a fake news detection system to differentiate fake news from real ones._

  _2.  To stop the spread of disinformation and fake news with AI-powered fact-checking and_
  _image verification._

  _3.  To determine whether or not the information is reliable._


# B. Planning the Project

[Project Planning](https://github.com/elleaminuddin/fakenewsdetection/blob/main/Progress%20and%20Files/Project%20Planning.pdf)
1. Project Management Life Cycle
2. Risk Identification Chart
3. Responsibility Assignment Matrices (RAM)
4. Members' Roles and Responsibilities
5. Modules/Components Budget Schedule Responsibility

# C. Implementing the Project Plan

##  Deliverables:

**1. Project Delivarables**
* Project Plan
* Final Project Report
* Lesson Learned Report
* Project Completion Form
* Close Contract

**2. Product Delivarables**
* A system that able to detect and differentiate the fake news from the real ones

##  Tasks and Estimated Costs
| Task  | Estimated Costs($) | Notes |
| --- | --- | --- |
| Acquisition | 449,460 | Preparation before start the development process of the system |
| Design | 140,340 | Data collection, system design |
| Restoration | 17,000 | Installation of software & materials required, system maintenance |
| TOTAL	| 606,800 | Estimated total |

##  Milestone Chart
| Milestone | Scheduled Completion | Actual Completion |
| --- | --- | --- |
| Planning | 10 February 2021 | 12 February 2021 |
| Design | 10 March 2021 | 11 March 2021 |
| Development | 30 March 2021 | 5 April 2021 |
| Testing | 21 April 2021 | 22 April 2021 |
| Implementation | 30 April 2021 | 30 April 2021 |

# D. Executing the Project
## Design 
Flow Diagram
![Flow Diagram](https://github.com/elleaminuddin/fakenewsdetection/blob/main/images/Flow.PNG)

## Coding
Web Scraping using beautifulsoup
![Web Scraping](https://github.com/elleaminuddin/fakenewsdetection/blob/main/images/WebScraping.PNG)

This is an example of the coding for web scraping. We use BeautifulSoup for the process. First, we need to import it. After that we need to request from the link. After that, we find the data that we want and scraping it. At the end we save it in txt form. We keep doing this with other data and some of them we are scraping it from a table.

### Algorithms during the testing phase and its' output
1. Naive Bayes Classifier
![Naive Bayes Coding](https://github.com/elleaminuddin/fakenewsdetection/blob/main/images/Naive%20Bayes.PNG)

Firstly, we initialize a multinomial Naive Bayes classifier. Next, we fit the classifier to the training data and predicted tags will be created. Then we apply the test model in the algorithms. After that the confusion matrix and the accuracy of this model are calculated. Lastly the precision, recall, f1-score and support for REAL and FAKE news are calculated. 

![Naive Bayes Output](https://github.com/elleaminuddin/fakenewsdetection/blob/main/images/NB_code.PNG)

2. Passive Aggressive Algorithms Classifier
![PAC code](https://github.com/elleaminuddin/fakenewsdetection/blob/main/images/PassiveAgre.PNG)

In passive aggressive classifier, firstly the passive aggressive classifier is initialized. After that, the classifier is fitted to the training data and the tags are created. The algorithm is applied to the testing data and accuracy for this model is calculated. Lastly, the precision, recall, f1-score and support for REAL and FAKE news are calculated. 

![PAC output](https://github.com/elleaminuddin/fakenewsdetection/blob/main/images/PAC_code.PNG)

3. Support Vector Machine Classifier
![SVM code](https://github.com/elleaminuddin/fakenewsdetection/blob/main/images/SVM.PNG)

SVM algorithm is applied to the training and testing data. After that, the accuracy, precision, recall, f1 score and support are calculated.

![SVM output](https://github.com/elleaminuddin/fakenewsdetection/blob/main/images/SVM_code.PNG)

4. Stochastic Gradient Descent Classifier
![SGD code](https://github.com/elleaminuddin/fakenewsdetection/blob/main/images/Stochastic.PNG)

For Stochastic Gradient Descent Classifier, the training and testing data are applied in the model. After that, the accuracy, precision, recall, f1 score and support are calculated.

![SGD output](https://github.com/elleaminuddin/fakenewsdetection/blob/main/images/SGDC_code.PNG)

## Project Result

_System interface_

![Interface](https://github.com/elleaminuddin/fakenewsdetection/blob/main/images/Output1.PNG)

_Real News detected_

![Output for Real News](https://github.com/elleaminuddin/fakenewsdetection/blob/main/images/Output2.PNG)

_Fake News detected_

![Output for Fake News](https://github.com/elleaminuddin/fakenewsdetection/blob/main/images/Output3.PNG)


# E. Completing The Project
 i. [Acceptance/Project Completion Form Sign-Off](https://github.com/elleaminuddin/fakenewsdetection/blob/main/images/customer%20acceptance.PNG)

 ii. [Lessons Learned](https://github.com/elleaminuddin/fakenewsdetection/blob/main/Progress%20and%20Files/Lessons%20Learned%20Fake%20News%20Detection.pdf)

 iii. [Final Project Report](https://github.com/elleaminuddin/fakenewsdetection/blob/main/Progress%20and%20Files/Fake%20News%20Detection%20Final%20Report.pdf)

 iv. [Close Contract](https://github.com/elleaminuddin/fakenewsdetection/blob/main/Progress%20and%20Files/Closing%20Contract%20Fake%20News%20Detection.pdf)

# F. Project Presentation
***
![Presentation Video](https://youtu.be/pTqdwtBJalg)
