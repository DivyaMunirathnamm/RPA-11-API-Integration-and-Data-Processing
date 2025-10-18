# RPA-11-API-Integration-and-Data-Processing
### NAME:DIVYA M
### REGISTER NUMBER:212223040043

## AIM:
To display a Welcome Message based on the user's role or name using If and Switch conditions in UiPath.

## ALGORITHM:
1.Get API Key from a weather provider (e.g., OpenWeatherMap).

2.Use Input Dialog to get the city name.

3.Create the API endpoint URL: Example: "https://api.openweathermap.org/data/2.5/weather?q=London&appid=YOUR_API_KEY&units=metric"

4.Use the HTTP Request activity:

* Method: GET
  
* URL: The full endpoint above

* Set Output to a variable (e.g., responseWeather)

5.Use Deserialize JSON to parse responseWeather.

6.Extract values like:

* Temperature: jsonObject("main")("temp").ToString
  
* Description: jsonObject("weather")(0)("description").ToString

7.Display the result in a Message Box.

## Program:
<img width="1919" height="1020" alt="image" src="https://github.com/user-attachments/assets/2aed4ce0-0d5e-41a5-ad4a-c854bb428907" />
<img width="1917" height="1019" alt="image" src="https://github.com/user-attachments/assets/89d303c2-7501-4148-b839-42b6a85520ac" />
<img width="1916" height="1019" alt="image" src="https://github.com/user-attachments/assets/ada23670-b72f-4699-b38b-863d50f4647e" />
<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/a8269439-238e-457a-b781-1cee37451a7c" />
<img width="1919" height="1014" alt="image" src="https://github.com/user-attachments/assets/dae2f746-c6d4-4881-a8c8-4374f48cc111" />



## OUTPUT:
<img width="1919" height="1022" alt="image" src="https://github.com/user-attachments/assets/aa5e1335-a0af-49ab-8f59-c5a619fd90db" />

<img width="1919" height="1012" alt="image" src="https://github.com/user-attachments/assets/decd97a7-414b-4cbc-b861-adcb5bd1278f" />

<img width="344" height="305" alt="image" src="https://github.com/user-attachments/assets/f380fe94-5fc2-40ac-9f72-c512a7384df3" />

## RESULT:
Hence we display a Welcome Message based on the user's role or name using If and Switch conditions in UiPath.


