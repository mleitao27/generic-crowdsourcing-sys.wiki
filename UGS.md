# USG
## Weather Sensors: Client vs. Server
The weather sensors are built using the [OpenWeatherMap](https://openweathermap.org/) API. This API offers weather data with a rate limit of 1000calls/day, due to the limitations of this API and others like it, it is necessary to research the best way to design the system in order to provide weather data to the app users. When it comes to this subject there basically 2 possibilities: the weather information is collected either by the client (mobile app) or by the server.

### Client Side
If the requests to get the data are made by the client implies that each user must have its own API key. Because it would not be sustainable to allow users to request data using a single API key, the key would reach its rate limit in a short period of time.
#### Pros
#### Cons

### Server Side
#### Pros
#### Cons

### Solution

## Wearable Sensors
### Apple
- Own OS
- Swift SDK

### Huawei
- Own OS
- Java SDK

### Samsung
- Own OS
- Java SDK

### Xiaomi
- Wear OS (Google)

### LG
- Wear OS (Google)

### Fitbit
- Own OS
- REST API
- Bought by Goolge in 2019

### Garming
- Own OS
- REST API