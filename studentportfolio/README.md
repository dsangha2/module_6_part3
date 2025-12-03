# Student Portfolio - DevOps Project

This is my personal student portfolio website for the DevOps course. I changed the template, added my own info and images and updated the files to match my project setup.

The main goal of this project is to show that I can:

- Build a small web app  
- Containerize it with Docker  
- Deploy it on Kubernetes  
- Set up a full CI/CD pipeline using GitHub Actions and Argo CD  

When I push any change to GitHub, the pipeline automatically builds a new image, updates the manifests and Argo CD deploys it to my cluster.

I also created a GitOps repo called **module_6_part3gitops** that Argo CD watches for updates.
