# Laravel Hello World API

A simple Laravel application that provides a REST API endpoint to return a "Hello World" JSON response.

## Features

- Simple REST API endpoint
- JSON response format
- Laravel 11 framework
- Ready-to-use development server

## Requirements

- PHP >= 8.2
- Composer
- Laravel 11

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd laravel-starter
```

2. Install dependencies:
```bash
composer install
```

3. Copy environment file:
```bash
cp .env.example .env
```

4. Generate application key:
```bash
php artisan key:generate
```

## Usage

### Start the Development Server

```bash
php artisan serve
```

The application will be available at `http://127.0.0.1:8000`

### API Endpoint

**GET** `/api/hello`

Returns a JSON response with a hello world message.

#### Example Request

```bash
curl -X GET http://127.0.0.1:8000/api/hello
```

#### Example Response

```json
{
  "message": "Hello World!",
  "status": "success",
  "timestamp": "2025-01-09T11:48:07.215051Z"
}
```

### Testing with Different Tools

#### Using curl
```bash
curl -X GET http://127.0.0.1:8000/api/hello
```

#### Using wget
```bash
wget -qO- http://127.0.0.1:8000/api/hello
```

#### Using HTTPie
```bash
http GET http://127.0.0.1:8000/api/hello
```



## Deployment

This project uses a Jenkins pipeline to build and deploy the application to a DigitalOcean Droplet.

### Prerequisites

- A DigitalOcean Droplet (Ubuntu 22.04+) with Docker installed and SSH access.
- A container registry (Docker Hub or DigitalOcean Container Registry).
- Jenkins with:
    - Docker CLI available on the build agent.
    - The following credentials configured:
        - `dockerhub-creds`: Your Docker Hub username and password.
        - `do-ssh-key`: Your DigitalOcean Droplet SSH private key.
        - `laravel-app-key`: A generated Laravel application key (`php artisan key:generate --show`).

### Setup

1.  Fork this repository.
2.  Create a new Jenkins pipeline and point it to your forked repository.
3.  In the Jenkinsfile, update the following environment variables:
    - `REGISTRY`: Your container registry (e.g., `docker.io/your-username`).
    - `IMAGE_NAME`: The name of the Docker image (e.g., `hello-laravel`).
    - `DROPLET_IP`: The IP address of your DigitalOcean Droplet.

### Deploy

To deploy the application, trigger a new build in Jenkins. The pipeline will automatically build the Docker image, push it to the registry, and deploy it to the Droplet.

### Rollback

To roll back to a previous version, you can manually re-run a previous successful build in Jenkins. Alternatively, you can SSH into the Droplet and manually run a previous Docker image:

```bash
docker stop hello && docker rm hello
docker run -d --name hello -p 80:80 \
    -e APP_ENV=production \
    -e APP_KEY=<your-app-key> \
    --restart unless-stopped \
    <your-registry>/<your-image-name>:<previous-git-sha>
```

## Project Structure



- `app/Http/Controllers/HelloController.php` - Controller handling the hello endpoint
- `routes/api.php` - API routes definition
- `bootstrap/app.php` - Application bootstrap configuration

## License

This project is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
