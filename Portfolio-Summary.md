# Trackora: Music Record Store Management System

Designed and built a full-stack, cloud-native information system for a vinyl record store, featuring real-time metadata integration, e-commerce workflows, role-based access control, and an interactive 3D UI.

- Developed a React, Vite, and Tailwind CSS frontend paired with a FastAPI and SQLAlchemy backend supporting JWT authentication and Discogs API catalog synchronization.
- Architected automated AWS infrastructure using Terraform, provisioning custom VPC networking, AWS RDS MySQL storage, and ECR container repositories.
- Configured production deployment pipelines: hosting static assets on S3 distributed via CloudFront, and running containerized APIs on EC2 behind an Nginx reverse proxy.
- Implemented automated CI/CD workflows using GitHub Actions for seamless frontend and backend builds, tests, and deployments.