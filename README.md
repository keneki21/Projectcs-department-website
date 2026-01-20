# Computer Science Department Website - DevOps Project

A professional static website for a university Computer Science Department, demonstrating complete DevOps practices including containerization, CI/CD pipelines, and multi-environment deployment.

[![CI - Development](https://github.com/YOUR_USERNAME/YOUR_REPO/actions/workflows/ci-development.yml/badge.svg)](https://github.com/YOUR_USERNAME/YOUR_REPO/actions/workflows/ci-development.yml)
[![CI - Staging](https://github.com/YOUR_USERNAME/YOUR_REPO/actions/workflows/ci-staging.yml/badge.svg)](https://github.com/YOUR_USERNAME/YOUR_REPO/actions/workflows/ci-staging.yml)
[![CI - Production](https://github.com/YOUR_USERNAME/YOUR_REPO/actions/workflows/ci-production.yml/badge.svg)](https://github.com/YOUR_USERNAME/YOUR_REPO/actions/workflows/ci-production.yml)

## 🌐 Live Deployments

- **Production**: [https://your-production-url.onrender.com](https://your-production-url.onrender.com)
- **Staging/QA**: [https://your-staging-url.onrender.com](https://your-staging-url.onrender.com)
- **Development**: [https://your-development-url.onrender.com](https://your-development-url.onrender.com)

## 📋 Project Overview

This project is a comprehensive DevOps implementation for a university Computer Science Department website. It includes:

- 5 responsive web pages (Home, Courses, Faculty, Admissions, Contact)
- Docker containerization using Nginx
- Complete CI/CD pipelines with GitHub Actions
- Multi-environment deployment (Development, Staging, Production)
- Git Flow branching strategy
- Automated testing and linting

## 👥 Team Members

| Sr # | Name | Roll Number | Role | Assigned Page | Workflow Created |
|------|------|-------------|------|---------------|------------------|
| 1 | [Team Lead Name] | [Roll#] | Team Lead | Home Page | CI/CD Production |
| 2 | [Developer 1 Name] | [Roll#] | Developer | Courses Page | CI/CD Development |
| 3 | [Developer 2 Name] | [Roll#] | Developer | Faculty Page | CI/CD Staging |
| 4 | [Developer 3 Name] | [Roll#] | Developer | Admissions Page | Additional Workflows |
| 5 | [Developer 4 Name] | [Roll#] | Developer | Contact Page | Additional Workflows |

## 🏗️ Project Structure

```
.
├── .github/
│   └── workflows/
│       ├── ci-development.yml      # CI pipeline for development
│       ├── ci-staging.yml          # CI pipeline for staging
│       ├── ci-production.yml       # CI pipeline for production
│       ├── cd-development.yml      # CD pipeline for development
│       ├── cd-staging.yml          # CD pipeline for staging
│       └── cd-production.yml       # CD pipeline for production
├── css/
│   └── style.css                   # Main stylesheet
├── index.html                      # Home page
├── courses.html                    # Courses page
├── faculty.html                    # Faculty page
├── admissions.html                 # Admissions page
├── contact.html                    # Contact page
├── Dockerfile                      # Docker configuration
├── .dockerignore                   # Docker ignore file
├── nginx.conf                      # Nginx configuration
├── .gitignore                      # Git ignore file
└── README.md                       # This file
```

## 🚀 Getting Started

### Prerequisites

- Git
- Docker
- Docker Hub account
- GitHub account
- Render.com account

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
   cd YOUR_REPO
   ```

2. **Open the website locally**
   
   Simply open `index.html` in your web browser.

3. **Run with Docker locally**
   ```bash
   # Build the Docker image
   docker build -t cs-department-website .

   # Run the container
   docker run -d -p 8080:80 cs-department-website

   # Access at http://localhost:8080
   ```

## 🌿 Git Flow Workflow

This project follows the Git Flow branching model:

### Branch Structure

- **`main`** - Production-ready code
- **`develop`** - Integration branch for features
- **`release/*`** - Release preparation branches (e.g., `release/v1.0`)
- **`feature/*`** - Feature development branches (e.g., `feature/contact-page`)
- **`hotfix/*`** - Urgent production fixes

### Workflow Steps

1. **Create a feature branch**
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes and commit**
   ```bash
   git add .
   git commit -m "Add: description of your changes"
   ```

3. **Push your feature branch**
   ```bash
   git push origin feature/your-feature-name
   ```

4. **Create a Pull Request**
   - Go to GitHub
   - Create PR from `feature/your-feature-name` to `develop`
   - Request review from team members
   - Wait for CI checks to pass

5. **After PR approval, merge to develop**
   - Merge the PR
   - Delete the feature branch

6. **Create a release**
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b release/v1.0
   git push origin release/v1.0
   ```

7. **Deploy to production**
   ```bash
   git checkout main
   git merge release/v1.0
   git push origin main
   git tag -a v1.0 -m "Version 1.0"
   git push origin v1.0
   ```

## 🔄 CI/CD Pipeline

### Continuous Integration (CI)

Each environment has its own CI pipeline that runs on push/PR:

#### Development CI (`ci-development.yml`)
- Triggers on: Push/PR to `develop`
- Steps:
  1. Lint HTML files
  2. Lint CSS files
  3. Build Docker image
  4. Test Docker container

#### Staging CI (`ci-staging.yml`)
- Triggers on: Push/PR to `release/*`
- Steps:
  1. Lint HTML files (strict)
  2. Lint CSS files (strict)
  3. Build Docker image
  4. Push to Docker Hub
  5. Test Docker container

#### Production CI (`ci-production.yml`)
- Triggers on: Push/PR to `main`
- Steps:
  1. Lint HTML files (strict)
  2. Lint CSS files (strict)
  3. Build Docker image
  4. Push to Docker Hub
  5. Security scan with Trivy
  6. Test Docker container

### Continuous Deployment (CD)

Each environment has automated deployment:

#### Development CD (`cd-development.yml`)
- Triggers on: Push to `develop`
- Deploys to: Render Development environment
- Auto-deploys without manual approval

#### Staging CD (`cd-staging.yml`)
- Triggers on: Push to `release/*`
- Deploys to: Render Staging environment
- Includes smoke tests

#### Production CD (`cd-production.yml`)
- Triggers on: Push to `main`
- Deploys to: Render Production environment
- Includes smoke tests and deployment tagging
- May require manual approval (configurable)

## 🔐 Secrets Configuration

### GitHub Secrets Required

Configure these secrets in GitHub Settings → Secrets and Variables → Actions:

#### Docker Hub Secrets
- `DOCKER_USERNAME` - Your Docker Hub username
- `DOCKER_PASSWORD` - Your Docker Hub password or access token

#### Render.com Secrets
- `RENDER_API_KEY` - Your Render API key
- `RENDER_DEV_SERVICE_ID` - Development service ID
- `RENDER_STAGING_SERVICE_ID` - Staging service ID
- `RENDER_PROD_SERVICE_ID` - Production service ID

#### Website URLs (for verification)
- `DEV_WEBSITE_URL` - Development website URL
- `STAGING_WEBSITE_URL` - Staging website URL
- `PROD_WEBSITE_URL` - Production website URL

### GitHub Environments

Create three environments in GitHub Settings → Environments:

1. **development**
   - No protection rules
   - Add development-specific secrets

2. **staging**
   - Optional: Add required reviewers
   - Add staging-specific secrets

3. **production**
   - Add required reviewers (Team Lead)
   - Add production-specific secrets
   - Optional: Add deployment branch rule (main only)

## 🐳 Docker Configuration

### Dockerfile

The project uses Nginx Alpine for a lightweight container:

```dockerfile
FROM nginx:alpine
RUN rm -rf /usr/share/nginx/html/*
COPY . /usr/share/nginx/html/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### Building and Running

```bash
# Build
docker build -t cs-department-website .

# Run
docker run -d -p 8080:80 --name cs-website cs-department-website

# View logs
docker logs cs-website

# Stop
docker stop cs-website
docker rm cs-website
```

## 🌐 Render.com Deployment

### Setting Up Render Services

For each environment, create a Web Service on Render.com:

1. **Create New Web Service**
   - Connect your GitHub repository
   - Choose "Docker" as the environment

2. **Configure Service**
   - **Name**: cs-dept-website-[env]
   - **Region**: Choose closest to your users
   - **Branch**: 
     - Development: `develop`
     - Staging: `release/*` (or specific release branch)
     - Production: `main`
   - **Docker Command**: Leave default or use custom nginx.conf

3. **Environment Variables** (if needed)
   - Can be configured per environment

4. **Auto-Deploy**
   - Enable for Development
   - Optional for Staging
   - Recommend manual trigger for Production (via CD pipeline)

5. **Get Service Details**
   - Note the Service ID from the URL
   - Note the deployed URL
   - Get API Key from Account Settings

## 📝 Development Guidelines

### Code Standards

- Use semantic HTML5
- Follow CSS best practices
- Maintain consistent indentation (2 spaces)
- Add comments for complex sections
- Ensure responsive design

### Commit Message Convention

Use the following prefixes:

- `Add:` New feature or file
- `Update:` Modify existing feature
- `Fix:` Bug fix
- `Docs:` Documentation changes
- `Style:` Formatting, CSS changes
- `Refactor:` Code restructuring
- `Test:` Adding or updating tests

Example: `Add: contact form validation`

### Pull Request Process

1. Ensure CI checks pass
2. Request review from at least one team member
3. Address review comments
4. Squash commits if needed
5. Merge only after approval

## 🧪 Testing

### Local Testing

```bash
# Test HTML validity
npm install -g htmlhint
htmlhint *.html

# Test CSS validity
npm install -g stylelint stylelint-config-standard
echo '{"extends": "stylelint-config-standard"}' > .stylelintrc.json
stylelint "css/**/*.css"
```

### Docker Testing

```bash
# Build and test
docker build -t test-image .
docker run -d -p 8080:80 --name test-container test-image
curl http://localhost:8080
docker stop test-container && docker rm test-container
```

## 📊 Monitoring and Logs

### GitHub Actions Logs

- Navigate to Actions tab in GitHub
- Select the workflow run
- Click on job to view detailed logs

### Render Logs

- Go to your service dashboard on Render.com
- Click on "Logs" tab
- View real-time deployment and runtime logs

### Docker Logs

```bash
docker logs <container-name>
docker logs -f <container-name>  # Follow logs
```

## 🐛 Troubleshooting

### Common Issues

**CI Pipeline Fails on Lint**
- Check HTML/CSS syntax
- Ensure files follow linting rules
- Review error messages in Actions logs

**Docker Build Fails**
- Verify Dockerfile syntax
- Check if all required files exist
- Ensure .dockerignore is correct

**Deployment to Render Fails**
- Verify Render secrets are correct
- Check Render service ID
- Ensure API key is valid
- Review Render dashboard for errors

**Website Not Accessible After Deployment**
- Wait 1-2 minutes for deployment to complete
- Check Render service status
- Verify DNS/URL configuration
- Review Render logs

### Getting Help

1. Check GitHub Actions logs for CI/CD errors
2. Review Render dashboard and logs
3. Contact team members via your communication channel
4. Consult course instructor for complex issues

## 📚 Resources

### Documentation
- [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/)
- [GitHub Actions](https://docs.github.com/en/actions)
- [Docker Documentation](https://docs.docker.com/)
- [Render Documentation](https://render.com/docs)
- [Nginx Documentation](https://nginx.org/en/docs/)

### Tools
- [HTMLHint](https://htmlhint.com/)
- [Stylelint](https://stylelint.io/)
- [Docker Hub](https://hub.docker.com/)

## 📄 License

This project is created for educational purposes as part of a DevOps course project.

## 🎓 Academic Integrity

This project is submitted as part of the DevOps course requirements. All team members have contributed to the development and deployment process as per the project guidelines.

---

**Submitted By**: [Team Lead Name]  
**Course**: DevOps  
**Semester**: 7th  
**Institution**: University of Computing & Programming  
**Date**: January 2026
