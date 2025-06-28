# Chạy ứng dụng demo

![image](https://github.com/user-attachments/assets/cfde2403-2e2c-42bf-910c-c242752a1e58)

## VD1. Ứng dụng FE
**Bước 1. Pull code và build image**

_Chú ý: Vì dùng win nên sẽ dùng terminal để chạy các lệnh này_

```
git clone https://github.com/docker/welcome-to-docker
cd welcome-to-docker

docker build -t welcome-to-docker .

```


**Bước 2: Run Image**

Once the build is complete, an image will appear in the Images tab. Select the image name to see its details. Select Run to run it as a container. In the Optional settings remember to specify a port number (something like 8089).


![image](https://github.com/user-attachments/assets/521dfc0b-c8f2-4d21-99a3-1a3b51ae963e)

![image](https://github.com/user-attachments/assets/e87f519f-c521-4812-b6db-707b1433df82)


## VD2. Ứng dụng BE
**Bước 1. Pull code và build image**

_Chú ý: Vì dùng win nên sẽ dùng terminal để chạy các lệnh này_

```
git clone https://github.com/docker/getting-started-app.git
cd getting-started-app

docker build -t getting-started-app .
```

Bước 2. Run + expose port
```
docker run -d -p 3001:3000 3a01ed69a606
```

Bước 3. Test
```
curl --location 'http://localhost:3001/items'
```
