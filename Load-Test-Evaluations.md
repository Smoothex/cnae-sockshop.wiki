# Test Scenario 1
### Setup
- 100 concurrent users
- 20 users spawned per second

### Results
[requests_1690385733.6977882.csv](https://github.com/Smoothex/cnae-sockshop/files/12174653/requests_1690385733.6977882.csv)
![number_of_users_1690385499](https://github.com/Smoothex/cnae-sockshop/assets/59439127/105ec96e-c698-48b5-92f8-c28966682585)

### Comments on the results
The following microservices are underperforming and could be improved:
- Cart (POST)
- Orders (POST)
- Login (GET)
- /catalogue - although the response time is good, this endpoint is the most called and could significantly improve the overall performance of the system

# Test Scenario 2
### Setup
- 500 concurrent users
- 500 users spawned per second

### Results
[requests_1690386041.4804142.csv](https://github.com/Smoothex/cnae-sockshop/files/12174709/requests_1690386041.4804142.csv)
![number_of_users_1690385830](https://github.com/Smoothex/cnae-sockshop/assets/59439127/3a024ded-7b28-4604-bf47-d2d5065f9195)

### Comments on the results
At a certain point, a lot of errors were experienced. This could be further investigated.

The following microservices are underperforming and could be improved:
- Cart (POST)
- Orders (POST)
- Login (GET)
- /catalogue - although the response time is good, this endpoint is the most called and could significantly improve the overall performance of the system