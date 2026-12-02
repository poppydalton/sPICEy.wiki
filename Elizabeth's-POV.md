# Elizabeth Shelton — Individual Experience Report

## 1. My Contribution
On [PepTalk](https://github.com/poppydalton/sPICEy), I worked as one of the coders. I build the front & back end of the website and connected it to the render & GCP. I also updated and changed the aesthetic of the website to better suit the theme of the content it's presenting. 

## 2. Independent Learning + Challenge + Response
Initially, my MongoDB website (https://elizabeth.barrycumbie.com/) was not functioning as expected. After discussing the issue with Dr. Cumbie, we discovered that despite my multiple code updates, the server was continuing to run the previous version of the code rather than the updated version. To resolve this, I used the command pm2 restart all --update-env, which restarted the processes and loaded the updated environment variables. This allowed the website to function correctly and operate consistently with my Render deployment.

I also encountered a couple of issues with my Google Cloud Platform (GCP) instance. The first occurred when the billing associated with my account became inactive, causing the instance to stop running. After moving the instance to a new billing account, its external IP address changed. As a result, I had to provide Dr. Cumbie with the updated IP address so the domain could be configured to point to the correct server. The instance also needed to be restarted, and I had to verify that the necessary applications and processes were running to ensure the website could connect properly.

The second issue had a similar cause but a different outcome. Once again, my GCP instance had stopped running due to a billing issue. However, this time, the external IP address remained unchanged, which initially led me to believe the problem was the same as the previous one. I later discovered, after asking Dr. Cumbie for assistance, that when the GCP instance stopped, it had also stopped running my app.js file. I had not initially realized that the application itself needed to be restarted separately from the instance. This experience helped me better understand the relationship between the cloud instance, the application process, and the services required to keep my website accessible.  

## 4. Decision + Judgment
My primary responsibility was to take my group's prompts, ideas, and concepts and turn them into functional applications. This involved understanding what my teammates envisioned, figuring out how to translate those ideas into an app, and implementing the features needed to bring the concept to life. I had to use creativity and problem-solving skills to turn abstract ideas into something practical and interactive while ensuring the final product aligned with the group's overall vision. Essentially, I served as the person responsible for transforming our brainstorming and planning into a working application.

## 5. Experience + Reflection
The overall experience of working on this project was tiring, not necessarily because of the amount of work involved, but because of the stress that came with coordinating and completing everything as a group. Due to overlapping schedules and conflicting availability, we were not always able to meet consistently. There were times when I was the only group member able to attend class meetings, while other times only one other member and I were available. This made the workflow somewhat drawn out and inconsistent, as I was not always able to receive timely feedback or input from the rest of the group. As a result, some tasks took longer than expected, and there were moments when I had to make decisions without knowing whether they fully aligned with everyone's expectations. However, whenever the group was able to communicate and provide feedback, the process became noticeably smoother and more efficient. This experience taught me how important consistent communication, collaboration, and availability are when working toward a shared goal. 

## Evidence
- [PepTalk Repository](https://github.com/poppydalton/sPICEy)
- [GitHub Issues](https://github.com/poppydalton/sPICEy/issues)
- [GitHub Milestones](https://github.com/poppydalton/sPICEy/milestones)
- [GitHub Wiki](https://github.com/poppydalton/sPICEy/wiki)
- [My GitHub Commits](https://github.com/poppydalton/sPICEy/commits/main/?author=silver-ruins)

## AI
AI was used in the process of speeding up the adding of pepper facts.