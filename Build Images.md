
### Build Rental Product Service and push to DockerHUB
    Build the service
    ```
    docker build -t rentalproduct:0.0.0 .
    ```

    Push Image to dockerhub
    ```
    docker login
    docker tag rentalproductservice:0.0.0 devbhaskar/rentalproductservice:0.0.0
    docker push devbhaskar/rentalproductservice:0.0.0
    ```

### Build Rental Product UI and push to DockerHUB
    $ docker build -t rentalproduct:0.0.0 .