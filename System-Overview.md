# Data flow

The overview of the data flow in our system would be that the user enters data on symptoms via the frontend (mobile application), the application then makes an API call to the hosted machine learning models to make predictions for the user. The predictions are displayed on the mobile application. 

User information such as name, weight, height and such not so frequently changed data will be sent to the database in the backend for storing. This information will be used by the machine learning models to make more accurate predictions on a user's medical state.  

The users enter a considerable amount of sensitive information. Therefore, when storing and transmitting this data between nodes we paid attention to security and integrity to ensure both privacy and correct results being displayed. If at any node the data is distorted, the advice the app gives a user would change and since this is medic related, it could cost lives. Therefore, integrity is of utmost importance.

The following image describes, how and what type of data flows through our system.

![image](https://github.com/cepdnaclk/e18-6sp-ML-based-patient-care-diagnostic/assets/73426961/a9dc1ac0-6a32-46a6-b07a-92300ab7cd2f)