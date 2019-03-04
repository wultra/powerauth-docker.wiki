***
**PowerAuth Docker documentation has been moved to: https://developers.wultra.com/docs/current/powerauth-docker/**

**Please use the new developer portal to access documentation.**
***

You can test whether the deployment of basic Docker images was correct.

Follow these steps:

1. Follow the [Getting Started instructions](./Getting-Started)

2. Access URL: [http://localhost:20010/powerauth-admin/login](http://localhost:20010/powerauth-admin/login)

3. Login with username: `admin`, password: `admin`:

![Preview](https://raw.githubusercontent.com/wiki/wultra/powerauth-docker/resources/images/pa-admin-login.png)

4. Create a new application, specify a name, e.g. `test`:

![Preview](https://raw.githubusercontent.com/wiki/wultra/powerauth-docker/resources/images/pa-admin-app-create.png)

The application is created with generated master public key, application key and application secret:

![Preview](https://raw.githubusercontent.com/wiki/wultra/powerauth-docker/resources/images/pa-admin-app-detail.png)