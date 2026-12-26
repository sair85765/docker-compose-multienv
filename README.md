# Task 3 – Docker Compose for Multi-Environment

## Project Overview

This project uses Docker Compose to deploy an Nginx web server for hosting a static website. Docker Compose simplifies container management by allowing services to be configured and started using a single YAML file.

An optional Watchtower service can be added to automatically check for and update container images.

## Technologies Used

- Docker
- Docker Compose
- Nginx
- Watchtower (Optional)
- HTML and CSS



## Implementation Steps

1. Install Docker and Docker Compose.
2. Create a static website using HTML and CSS.
3. Create a `docker-compose.yml` file.
4. Configure the Nginx service to host the static website.
5. Map port 80 of the host machine to port 80 of the container.
6. Optionally configure Watchtower for automatic container image updates.
7. Start the services using Docker Compose.
8. Verify the running containers and access the website through a browser.

## Commands

| Action | Command |
|---|---|
| Start dev | `docker compose up -d` |
| Start prod | `docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d` |
| With Watchtower | `docker compose --profile watchtower up -d` |
| Logs | `docker compose logs -f` |
| Watchtower logs | `docker compose logs watchtower` |
| Stop | `docker compose down` |
| Stop with Watchtower | `docker compose --profile watchtower down` |
| List containers | `docker compose ps` |
| Health check | `curl http://localhost:8080/health` |

## Access the Website

Open the following URL in your browser:

```text
http://localhost
```

If deployed on an AWS EC2 instance, use:

```text
http://EC2_PUBLIC_IP
```

Ensure that inbound port 80 is allowed in the EC2 Security Group.

## Watchtower (Optional)

Watchtower monitors running containers and checks whether newer images are available. When configured, it can automatically update containers using newer images.

## Screenshots

Add implementation screenshots inside the `screenshots` folder:

1. Docker Compose configuration.
2. Successful Docker Compose execution.
3. Running Nginx container.
4. Static website displayed in the browser.
5. Watchtower container running (if implemented).


## Result

Successfully deployed an Nginx static website using Docker Compose. Container management is simplified through a single configuration file, with optional automatic image updates using Watchtower.

## Conclusion

This project demonstrates how Docker Compose simplifies multi-container application deployment and management. It also introduces container monitoring and automatic image updates using Watchtower.


