## AWS E2E Setup

1. Create a Cognito User Pool
2. Add an app client, making sure to enable `ALLOW_USER_PASSWORD_AUTH` auth flow.
   Store this client ID in the environment variable `COGNITO_CLIENT_ID`.
3. Create groups in the pool: `dolphin`, `manta`, and `shark`.
4. Create a user (ex. `user@example.com`).
   Store the credentials in `COGNITO_USER_EMAIL` and `COGNITO_USER_PASSWORD`.
5. Create a user (ex. `flipper@example.com`) and add to group `dolphin`.
   Store the credentials in `FLIPPER_EMAIL` and `FLIPPER_PASSWORD`.
6. Create a user (ex. `ray@example.com`) and add to group `manta`.
   Store the credentials in `RAY_EMAIL` and `RAY_PASSWORD`.
7. Create a user (ex. `blue@example.com`) and add to group `shark`.
   Store the credentials in `BLUE_EMAIL` and `BLUE_PASSWORD`.

Set `COGNITO_REGION` with the AWS region in which you created your user pool.

## Create user pool

### Configure sign-in experience

<img width="802" alt="step-1_config-sign-in" src="https://user-images.githubusercontent.com/9872839/178252351-49a4aba7-4c72-432a-b438-4769e6824972.png">


### Configure security requirements

<img width="662" alt="step-2_config-security-requirements" src="https://user-images.githubusercontent.com/9872839/178252312-49d23ffe-31a5-4e32-bf33-4ee34ae5318d.png">


### Configure sign-up experience

<img width="662" alt="step-3_config-sign-up" src="https://user-images.githubusercontent.com/9872839/178252278-5ba39d59-9abc-4f0a-8565-764377dde5b7.png">


### Configure message delivery

<img width="662" alt="step-4_config-message-delivery" src="https://user-images.githubusercontent.com/9872839/178252249-39f1a9e3-f918-4631-ac1a-45f5ee7906ee.png">


### Integrate your app

![step-5_integrate-your-app](https://user-images.githubusercontent.com/9872839/178252218-d4717f31-684b-4de8-8075-a9df08ab6c8d.png)


### Review and create

![step-6_review](https://user-images.githubusercontent.com/9872839/178252190-a2823731-2566-41d0-bf8c-e4030ec83808.png)


### Congrats

That's done ! Now let's go to create users and group used by e2e tests !

## Fill the user pool

### Create simple user

<img width="751" alt="create-user" src="https://user-images.githubusercontent.com/9872839/178252142-7dd1bdbc-0853-4eba-8d90-0000d8687482.png">


### Create admin user

<img width="751" alt="create-admin-user" src="https://user-images.githubusercontent.com/9872839/178252107-b100701c-6142-4f40-bd95-74ef04c66960.png">


### Create admin group

<img width="751" alt="create-admin-group" src="https://user-images.githubusercontent.com/9872839/178252081-e8838b92-5e14-4944-9652-78602a468258.png">


### Add admin group to admin user (expected)

<img width="1448" alt="admin-user-final" src="https://user-images.githubusercontent.com/9872839/178252056-02adc00e-5b2f-463d-8b79-4a7482194503.png">


### Congrats

Perfect ! There is one last step missing to be able to run the test !



## Configure dotenv file

```sh
COGNITO_CLIENT_ID=YOUR_COGNITO_APPLICATION_CLIENT
COGNITO_REGION=COGNITO_REGION
COGNITO_USER_POOL_ID=USER_POOL_ID
FLIPPER_EMAIL=flipper@dolphin.com
FLIPPER_PASSWORD=password
BLUE_EMAIL=blue@shark.com
BLUE_PASSWORD=password
MOBY_EMAIL=moby@whale.com
MOBY_PASSWORD=password
RAY_EMAIL=ray@manta.com
RAY_PASSWORD=password
COGNITO_USER_EMAIL=user@mail.com
COGNITO_USER_EMAIL_ADMIN=admin@mail.com
COGNITO_USER_PASSWORD=password
COGNITO_USER_PASSWORD_ADMIN=password
```



## Run the tests

```sh
npm run test
```

