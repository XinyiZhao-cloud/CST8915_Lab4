# CST8915 Lab 4: Introduction to Docker

**Student Name**: Xinyi Zhao    
**Student ID**: 040953633    
**Course**: CST8915 Full-stack Cloud-native Development    
**Semester**: Winter 2026    

---

## Demo Video

🎥 https://youtu.be/MujwylNW8Bk

---

## Technical Explanations

### What are the main differences between a Docker image and a Docker container?
A Docker image is a read-only blueprint that contains the application code, dependencies, and configuration. A Docker container is a running instance of that image, executing the application in an isolated environment.

### Explain how Docker's layered architecture improves efficiency.
Docker’s layered architecture improves efficiency through caching and layer reuse. Unchanged layers are reused during builds, which speeds up image creation, reduces storage usage, and makes distribution more efficient.

### Why does each container get its own writable layer?
Each container has its own thin writable layer on top of the read-only image layers. This allows file changes without modifying the original image. It ensures container independence while allowing multiple containers to share the same base image efficiently.

### What are the benefits of using Docker Compose over running containers individually?
The key benefits include simplified configuration, streamlined service management, automated networking, environment consistency, efficient workflows, easier dependency handling, and data persistence.
Overall, Docker Compose reduces the complexity of managing multiple containers by defining everything in a single configuration file and running it with one command. This makes the setup more organized, repeatable, and reliable, especially for multi-service applications.

---

## Acknowledgments
Grammar tools and AI-assisted resources were used to review technical explanations and ensure clarity, accuracy, and correct spelling.


