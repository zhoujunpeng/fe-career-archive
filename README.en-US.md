

# Frontend Knowledge Base

This repository summarizes the technologies I have explored since starting my career in 2014. Due to varying business scenarios and differing depths of technical expertise, the details listed for each technology represent only what I have encountered or specifically studied, and do not cover every aspect.

This repository is for recording and reference only, with no other purpose.

## Technical Roadmap

![](./assets/roadmap.png)

- In March 2013, while pursuing my graduate studies, I joined SAP Shanghai Research Institute as an intern. My work primarily focused on an SVG-based Charts library;
- In April 2014, I joined Youku through campus recruitment. Initially, my work was primarily focused on front-end page development, and later involved rich text editors;
- In April 2016, I joined 58 Daojia. My focus shifted to front-end engineering, front-end/back-end separation, and a small portion of business-layer development (H5/mini-programs);
- In February 2017, I joined Sogou Maps. Approximately half of my time was spent on standard Web development (primarily Vue), and the other half on graphics programming (SVG/WebGL);
- In September 2019, I joined Tencent. Up to now, my work has focused on system design, with specific technologies primarily involving React and Node.js.

Based on the above technical roadmap, this repository will focus on documenting the following technologies and details (to be improved).

### Fundamentals
Fundamentals are mainly concentrated in HTML5 and JavaScript.
#### HTML5
Among the many new features of HTML5, the only one I have used the most and explored the most deeply is Web Workers:
- Main-Worker multi-threading model
- Worker thread management
  - Communication
  - Actor Model: [Managing Web Worker Multi-threading with the Actor Model](https://github.com/zhoujunpeng/fe-career-archive/issues/1)
- Security Sandbox

#### JavaScript
The core difficulties of the JavaScript language itself mainly manifest in asynchrony and its various extensions:
- Asynchrony
- Generator
- Promise

JavaScript is highly flexible. Although the term "metaprogramming" may sound unfamiliar, its application frequency in actual work is quite high:
- Metaprogramming

#### Node.js Server Programming
The challenge of developing Web Servers with Node.js is not just about Node.js itself; it first requires a certain foundation in server-side development:
- Networking
  - HTTP(S)
  - TCP
  - WebSocket
- Concurrency & QPS
- Authentication & Authorization
  - OAuth
  - Single Sign-On (SSO)
- Message Queues
- Caching
  - Redis
  - LRU Algorithm
- Security
  - Cryptography
    - Symmetric Encryption
    - Asymmetric Encryption
  - Protocols
    - TLS/SSL
  - Security Attacks & Defenses
    - XSS
    - CSRF
    - Man-in-the-Middle (MitM)

Following that, combined with the characteristics of Node.js itself:
- Asynchrony
  - Promise
  - Event Loop
  - Timer
  - CLS (Continuous Local Storage) Issues
- Child Processes
- Frameworks
  - Koa
  - Express
- I/O
  - Buffer: [Comparing Buffers in WebGL and Node.js](https://github.com/zhoujunpeng/fe-career-archive/issues/6)
  - Stream
- Deployment
  - Clustering
  - Load Balancing
- Monitoring
  - Daemon Processes
  - Inter-Process Communication (IPC)
  - CPU Load
- Testing
  - Unit Testing
  - Stress Testing
  - Benchmark Testing

### Frameworks
I have only used Vue and React:
- Vue
- React

As well as related ecosystems and theories:
- VDOM
- Diff
- Redux: [Comparing Redux/Mobx/Akita/Vuex - Choosing the Best State Management Solution for Low-Code Scenarios](https://github.com/zhoujunpeng/fe-career-archive/issues/5)
  - Flux
  - Redux Saga

### Tools
I started using Webpack from v1, and it has now evolved to v4:
- Webpack

As well as the increasingly popular TypeScript:
- TypeScript

### Engineering
- Continuous Integration
- Monitoring and Alerting
  - Client-side
  - Node.js
- Performance Optimization
  - Standard Web Projects
  - WebGL
- Logging
- Data Analytics

### Graphics Programming
Graphics programming is a relatively niche vertical field for front-end development. Although front-end developers interact with graphics almost daily, UI graphics based on HTML and CSS are very convenient programming techniques. However, this convenience comes at the cost of slightly reduced customization capabilities.

In the field of graphics programming, primitives are generally understood as the smallest, most fundamental graphical elements that developers can manipulate. The more types of primitives and the smaller their units, the greater the space for customization. CSS only has one primitive: the rectangle, known as the CSS Box Model. Traditional front-end pages are constructed by stitching together these boxes.

SVG is a more low-level graphics programming technology than CSS, and it is vector-based. In practice, the most common use case for SVG is as font icons, mainly leveraging its vectorization advantages. However, SVG is actually quite feature-rich, and many CSS capabilities are borrowed from it, such as `transform`. It also has far greater dynamic capabilities than CSS, such as component reuse (the Web Components specification is very close to SVG), and more. Besides font icons, the most common use case for SVG is Charts.
- SVG
  - Basic Primitives
  - Raw `transform`
  - Component Reuse - `use` and `xlink`
  - Complex Application Practice: [The Dynamic Beauty of SVG - Reflections on the Refactoring of Sogou Subway Map](https://github.com/zhoujunpeng/fe-career-archive/issues/2)

Canvas is a more low-level graphics programming technology than SVG, divided into two types: 2D and 3D (WebGL). 2D is a relatively high-level technology; as the name implies, it only has X and Y axes, with two primitives: rectangle (`rect`) and path. Canvas 2D provides a rich set of path drawing APIs, such as arcs and Bezier curves, as well as coordinate manipulation APIs like `translate` and `rotate`. I have not used Canvas 2D extensively and lack deep experience in it; my focus has been mainly on Canvas 3D - WebGL.

WebGL is the most low-level graphics programming technology in the front-end domain and is also the technology closest to computer graphics theory. Currently, some universities use WebGL as a teaching medium for computer graphics (previously, OpenGL was widely used).

- WebGL
  - Basic Primitives
  - Rendering Pipeline
    - From CPU to GPU
    - Affine Transformations
      - Orthographic Projection
      - Perspective Projection
    - Mathematics
      - Matrices
      - Vectors
      - Cartesian Coordinates
      - Triangulation
    - Shader Programming
      - Data - `attribute`, `uniform`, `varying`
      - Buffer: [Comparing Buffers in WebGL and Node.js](https://github.com/zhoujunpeng/fe-career-archive/issues/6)
    - Antialiasing
      - Causes of Aliasing
      - FXAA
    - Textures
      - Data Textures
      - Image Textures
      - Multi-Textures
    - Camera
  - Interaction
    - The Most Basic Transform - Matrices
  - Performance Optimization
    - CPU
      - TypedArray
      - Garbage Collection (GC)
      - Data Integration
    - GPU
      - Stencil Test
      - Z-Buffer
      - Attribute vs Uniform
  - Best Practices
    - Web Worker Multi-threading
    - WebAssembly
    - Sogou Maps WebGL Engine Architecture

### Serverless
- FaaS

### Industry Knowledge
- WebGIS: [WebGIS vs WebGL Graphics Programming](https://github.com/zhoujunpeng/fe-career-archive/issues/4)
  - Coordinate Systems
  - GeoJSON
  - Mercator Projection
  - Tiles
    - Coordinates
      - Latitude and Longitude
      - Mercator Coordinates
      - Screen Coordinates
      - Tile Coordinates
        - x
        - y
        - level
    - Data
      - Tile Pyramid
      - Tile Tiling
        - Land and Ocean
        - Buildings
        - Cross-Tile Data
      - View Bound / Frustum
  - POI
    - Layout
    - Collision Detection
      - R-Tree Algorithm
