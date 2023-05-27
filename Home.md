## Introduction
**PseudoRESTAPI** is a passion project that I have built and continue to maintain in my free time.

I had three goals in mind when I started with this project:

- To create a valuable tool for developers and QA engineers. One common pain point experienced by developers when creating client prototypes is the need for server fetching. While developers with backend engineering knowledge can create their own server applications, the effort may not always be justifiable, especially when time constraints are present.  To address this, I developed **PseudoRESTAPI** as a platform that offers a faster way to develop and deploy mock servers. Additionally, professionals like QA engineers can benefit from this tool for practicing manual and automated API testing.

- To learn Nuxt3 with Supabase. Vue3 is one of my favorite front-end frameworks, and when Nuxt3 was officially released in 2022, I was thrilled to learn and utilize this technology in a project. Additionally, I have been tinkering with Supabase for over a year now, making it a natural fit to combine both technologies for this project.

- To deploy a _"production-ready"_ open-source project. While I have previously worked on personal open-source projects, only [Space Distortion](https://netervati.itch.io/space-distortion) was released as production-ready. Since 2022, I have been eager to start another project, and **PseudoRESTAPI** presented the perfect opportunity for me to do so.

## Architecture
![Architecture](https://cgspqoueygtgcuofenqv.supabase.co/storage/v1/object/public/docs/architecture.png?t=2023-05-27T19%3A12%3A15.089Z)

**PseudoRESTAPI** has two main applications: the web and the gateway.

The web application serves as the interface where users can create resources that are accessible through the gateway application. The gateway exposes these resources through a RESTful endpoint, which the user also creates within the web application. Unlike the web application, the gateway handles authentication via the [basic scheme](https://datatracker.ietf.org/doc/html/rfc7617). Further details on this topic will be discussed later in the wiki.