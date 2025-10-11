# Unity WebGL to AWS Deployment

Live Demo: http://unity-webgl-game-77cc744e.s3-website-us-east-1.amazonaws.com

##  About
Deploy Unity WebGL games to AWS cloud with Docker & Terraform

##  Tech Stack
- Unity 3D + WebGL
- Docker + Nginx  
- Terraform
- AWS S3 + CloudFront

##  Run Locally
```bash
docker build -t unity-game -f Docker/Dockerfile .
docker run -p 8080:80 unity-game
 Deploy to Cloud
bash
cd Terraform
terraform init
terraform apply
📁 Project Structure
text
├── UnityProject/     # Game source
├── Docker/          # Container config
├── Terraform/       # AWS infrastructure
└── README.md        # This file
🔗 Links
S3 Website: http://unity-webgl-game-77cc744e.s3-website-us-east-1.amazonaws.com

CloudFront: https://d39niu197lw7ia.cloudfront.net