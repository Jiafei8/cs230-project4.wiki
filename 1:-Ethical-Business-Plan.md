# 1. A. Company Name
**Swans Emergency Health and Safety Alert (SEHA)**

# 1.B. Long-Term Vision Statement
## 1.B.1 Goals

SEHA's goals include helping hospitals locate patients during disasters and assist them during health emergencies. Our service is ideal for hospitals experiencing staffing shortages or caring for large numbers of patients. Our service automatically logs patients' vitals and medical crises.

SEHA will provide safety services to hospitals. Patients will be given smart IoT hospital wristbands with unique IDs. These wristbands will track and monitor a patient’s location, vitals, and other health records. Additionally, hospitals using our services will set up checkpoints using security cameras and facial recognition technology to identify patients. These checkpoints will be set up in public areas, not private patient rooms. On behalf of patients, doctors will upload their image data to the app’s dashboard. During medical emergencies or natural disasters, doctors can easily access this information to locate patients in need and track them down if they are displaced. If a patient suffers a health emergency, their wristband will blink red and notify hospital staff of their location and condition. Checkpoints and wristbands provide redundancy if checkpoints fail or wristbands are lost.

Our service also comes with an app for hospital administrators, doctors, and hospital staff. Hospital administrators can access a dashboard where they can manage a registry of all patients, view a log of patient activity, and manage checkpoint and wristband status. Individual doctors can access a dashboard with information about the patients under their care. A doctor can connect the app to a patient's wristband to pull up and update their medical records. Hospital staff will have access to patient location data, basic information like their ID, and whether they're in an active emergency. They can call doctors over. All three groups should see a list of patients who've passed through a checkpoint.

One use case may be during an earthquake. Patients may scatter across a hospital, be unable to evacuate, or experience medical crises. With our wristbands and checkpoints, missing patients can easily be located and identified. A doctor or staff member can pull up the list of hospital checkpoints and see which patients passed by them if a patient breaks or takes off their wristband. Doctors can view the locations of patients under their care. The app sends notifications about patients suffering active emergencies and shares their locations with staff.

## 1.B.2 Idea Origination
(EH): My grandmother is 80 years old, has type 2 diabetes, and uses a wheelchair. During the past year, she has experienced crises as a result of low blood sugar, being unable to communicate her needs or stay upright. She lacks English fluency, adding to struggles in verbal communication with healthcare providers. Within the past year, my family has had to take her to Kaiser Permanente San Leandro Medical Center in San Leandro, a large, five-floor complex. Somebody like my grandmother may have problems leaving her room and verbally asking for assistance. Elevators may get shut down during disasters, leaving her stranded on an upper floor. If she experiences low blood sugar while visiting the hospital cafeteria, using the restroom, or waiting for her doctor to return, she may not receive immediate help. With a service like ours, her wristband would notify her doctor or nearby staff about her location and health status. 

## 1.B.3 Purpose/Values/Mission
SEHA's purpose is to ensure that no patient is left behind during health emergencies or natural disasters. We seek to relieve the extreme administrative burdens faced by hospitals, should they be short-staffed and unequipped to handle crises. Our mission is to use technology for good, addressing public health concerns and caring for those in need. Aside from assisting patients, we aim to offer our services to hospital administrators.

We uphold the "**do no harm**" clause of the Hippocratic Oath. Our services should not unnecessarily put any patient at risk by neglecting their needs. Another priority of ours is **confidentiality and data privacy**. We will never share patient data or personal information with third parties. Our services will be accessible to individual hospitals instead of the company or the outside world to prevent data from being exploited for surveillance or identity theft. Different permission groups, like administrators, doctors, and hospital staff, will have access to enough information as they need to care for a patient or locate those in need. 

Above all, we emphasize **patient consent**. Patients will only be assigned a wristband and be included in our facial recognition algorithms if they explicitly permit signed forms. Should a patient not be able to consent due to medical incapacity, we must get permission from their family or caretakers. 

## 1.B.4 Key Questions
A key question to ask is whether our services are **effective** at helping patients and hospital staff during emergencies. A way to measure this is to keep a log of those helped during crises. Another way to measure this is to compare the average workload of hospital staff before adopting our services and afterwards. We aim to reduce the work done and stress experienced by staff, not add to it. 

A second key question is whether patient data is stored **securely**. SEHA requires patients to divulge large amounts of information, such as their name, health status, and facial biometrics. Thus, we must ensure that patient data is not shared or requested unless necessary and with the right authorization groups.

A final question to ask is whether our technology is **accurate**. Patients' facial features, location, and vitals should be correctly detected.

# 1.C. Strategy with Ethical Impacts AND Ethical Safeguards:
## 1.C.1 – OKR 1 
### 1.C.1.1 OKR 1 Objective and Key Result
SEHA's checkpoints must be designed to identify patients through facial recognition. Key stakeholders include hospital staff and doctors who rely on this data to locate patients and get them care. The patients being scanned are another set of key stakeholders. Should they be identified incorrectly, this could lead to confusion between patients and harm done to those who cannot seek adequate care in time. Another set of stakeholders are individuals in the background of each scan, including non-patients like hospital staff. Hospital administrators are another stakeholder group. The status of each checkpoint should be reported to the administrator dashboard in a timely fashion. SEHA must not confuse non-patients with patients or include them in a hospital's dataset. We need to ensure that facial recognition is equitable. It should identify people correctly regardless of race, gender, skin tone, disability, or any other traits. We also need to keep in mind that facial recognition may have trouble identifying patients with visible health conditions. 

### 1.C.1.2 OKR 1 Metric(s) with Experiment(s)
One metric to measure success is to submit our facial recognition algorithm to the NIST (National Institute of Standards and Technology) every four months to be professionally assessed. According to the widely recognized NIST Facial Recognition Vendor Test (FRVT), two critical errors in facial recognition should be kept to a minimum: the False Negative Identification Rate (FNIR) and False Positive Identification Rate (FPIR). If a facial recognition algorithm has a high FNIR, the algorithm inappropriately reports no match between an individual and an image in its dataset. By contrast, a high FPIR means an algorithm falsely matches an individual and an image. The NIST sets a threshold for false positives at 0.003% and a false negative rate of 0.05%[1]. We should ensure that our facial matching algorithm meets these standards each time we submit our algorithm for an evaluation. NIST also performs separate assessments of accuracy when detecting different demographic groups, recording minimum and maximum error rates. The difference between maximum and minimum FNIR and FPIR rates per demographic group should be <0.01 in line with the highest performing models[2].  

Another method to measure success is to measure elapsed time between patient facial detection and a match from the algorithm. Ideally, we should achieve a latency rate less than 100 milliseconds, especially if several scans occur at the same time. An experiment to test latency would be to perform load testing on our 

### 1.C.1.3 OKR 1 Ethical Impact(s)/Issue(s)
todo: fill out this section
1. https://spectrum.ieee.org/facial-recognition-gone-wrong
2. https://pages.nist.gov/frvt/html/frvt11.html
3. https://www.nist.gov/speech-testimony/facial-recognition-technology-part-iii-ensuring-commercial-transparency-accuracy
4. https://fas.org/publication/face-recognition-bias/

### 1.C.1.4 OKR 1 Ethical Safeguards

## 1.C.2 – OKR 2 
### 1.C.2.1 OKR 2 Objective and Key Result
SEHA's wristbands and checkpoints should accurately report a patient's location in a hospital. The service must be effective for hospitals with complex layouts. It should be able to report what room and floor a patient is currently in. It should also be adaptable for hospitals with complex layouts such as multiple buildings or outdoor spaces. Key stakeholders include hospital staff and doctors who rely on the SEHA app to display patients nearby. Another group of stakeholders is the patients, who need to be tracked in cases of medical emergencies or displacement. We should consider that patients may need assistance to turn the wristbands on and connect them to SEHA. Finally, a stakeholder may be hospital administrators. The administrator dashboard needs to be updated live with the whereabouts of all patients for the purpose of analytics. 

### 1.C.2.2 OKR 2 Metric(s) with Experiment(s)
### 1.C.2.3 OKR 2 Ethical Impact(s)/Issue(s)
### 1.C.2.4 OKR 2 Ethical Safeguards

## 1.C.3 – OKR 3 
### 1.C.1.1 OKR 3 Objective and Key Result
SEHA's wristbands must quickly and accurately report an individual's ID, medical conditions, and vitals. The wristband should blink red in case of an obvious medical emergency; for example, if a patient experiences a stroke. Hospital staff should be able to use SEHA's app and access this information after syncing with a patient's wristband. Key stakeholders include doctors who need to access a detailed log of patient data to effectively deliver care. Hospital staff should also be notified on the SEHA app of patients experiencing an emergency, but they should not receive patients' personal information. Finally, patients are impacted. Should the wristbands lag or take too long to capture patient information, they could be placed in active danger. 
 
### 1.C.3.2 OKR 3 Metric(s) with Experiment(s)
There are multiple devices on the market already that track detailed medical information, be it luxury items suchas smartwatches or purely medical devices like Continous Glucose Monitors. In the case of pure medical devices, many of which track information and data, the wristband will merely take the information that is being tracked and submit to the SEHA profile while taking into consideration any anomoly that may arise before alerting either the person and/or EMS. With the case of luxury items such as smartwatches, pedometers, and fitbits, the device is required to be above the standard of a current apple smartwatch. The SEHA wristband must be able to accomplish a mean bais that is more than -0.27 bpm and closer to a 0.01 bais, a blood oxygen low bais that is more than -0.04%, accuracy for sleep and step count should aim to be above the moderate level that an apple smartwatch is able to track [1]. the SEHA Wristband should make estimation on energy expenditures base on activity levels and aim for a moderate level of accuracy. the bands should contain a gryoscope, a gps tracker, and a portable person meter 360 (PPM 360) for the sake of better locating a person. On top of being able to track and monitor the health of the user the Wristband should be equiped with 5G or better connection with an approximate up time of 23 hours, 59 minutes, 59 seconds atleast. 

The test for these metrics is to take 4 groups, one of which should be offsite in an eviroment near a hospital, the other 3 groups will be on site. Group A will consist relatively healthy people that are about average in activity levels, Group B will also contain healthy people but with a relatively high levels, Group C will contain a population of 30% Unhealthy people, or people with medical conditions, and people who are below average in terms of activity level, with 70% being an unmonitored population that helps the 30% incase the test area gets dangerous or an unintend act occurs during testing. the on site groups will be sent to the site that maybe a constructed and safe recreation of a dilapitated building or in a forested area where there may be a possible chance of internet coverage shortage. A fifth group will be instructed by both a portable monitor system and a radio to the offsite group who will have a larger monitor system that can gauge both severity and location where each group will be and the most effective way to retrieve each group. Group A and B will be position in areas where it will be harder to track with group A being in more precarious positions. Group B will be in easier position for the sake of protecting the examinees. the test should be completed 80 to 100 times before roll out with a high level of confidence in the results based on the metrics. 

Lastly the wristband must be able to contain a charge that is both easily replaceable, rechargeable and able to last at least a day and a half of consistent use and and atleast 3-4 days with low activity, and fast rate charge of around 4 hours atmost. For battery testing, the battery will not be field tested and will be lab tested. the manufactured batterys will be regularly tested before being sent out.


### 1.C.3.3 OKR 3 Ethical Impact(s)/Issue(s)
The Seha wristband will need to be charged and power which provides the issue of waste byproducts which could lead to enviromental damage. the wristbands are also tracking and sending a massive amount of information from one area to another consistently, which can lead to the issue in regards to privacy. lastly the wristbands have the potential to be hacked and exploited by thirdparties that may not have the best intentions, either using information to cause harm or take information for profit. 

### 1.C.3.4 OKR 3 Ethical Safeguards

1. https://pmc.ncbi.nlm.nih.gov/articles/PMC12823594/

## 1.C.4 – OKR 4 
### 1.C.4.1 OKR 4 Objective and Key Result
SEHA must achieve high customer trust and satisfaction. Key stakeholders include hospital administrators who choose to use our services, doctors who rely on our service to deliver care, and hospital staff who may need to notify doctors about individual patients. Another group to consider is patients, especially those who experience active medical emergencies or go missing during disasters. Customer trust and satisfaction should be measured for every aspect of service: the app, wristbands, facial recognition checkpoints, and administrator and doctor dashboards.

### 1.C.4.2 OKR 4 Metric(s) with Experiment(s)
### 1.C.4.3 OKR 4 Ethical Impact(s)/Issue(s)
### 1.C.4.4 OKR 4 Ethical Safeguards