# Validating architectural migration hypotheses from monolith to microfrontend through an empirical case study

## description

Modern web applications increasingly face challenges related to scalability, team autonomy, and deployment agility as they grow in size and complexity. Monolithic frontend architectures, while straightforward to develop in early stages, tend to become bottlenecks as multiple teams work on the same codebase, resulting in long build times, tightly coupled deployment pipelines, and reduced development velocity over time. Microfrontend architecture has emerged as a promising solution, extending the principles of microservices to the frontend layer by decomposing a single application into independently deployable units. However, despite growing industry adoption, empirical evidence comparing quantitative and qualitative outcomes of such migrations remains scarce.

This thesis investigates the migration of eSUSTAV, a real-world multi-tenant web platform used within student organization infrastructure, from a monolithic monorepo structure to a microfrontend architecture implemented using Webpack Module Federation. The platform consists of six distinct application modules: eINFO, eADMIN, SUPRACH, eAKTIVNOSTI, ePARTNERI, and eIZBORI, built on React and TypeScript, making it a representative case study for mid-scale frontend migrations.

The research adopts a hypothesis-driven methodology. Prior to implementation, six architectural hypotheses are formulated: (H1) incremental build time will decrease by at least 50% when changes are isolated to a single module, (H2) parallel module builds will reduce total CI/CD pipeline time by at least 30%, (H3) lazy loading will reduce Time to Interactive for the initial load by at least 25%, (H4) individual modules can be deployed independently without rebuilding or redeploying other modules, (H5) runtime memory consumption will decrease by at least 20% as only actively-used modules are loaded, (H6) build infrastructure costs will decrease by at least 25% due to Nx caching and affected build strategies. Each hypothesis is systematically tested by collecting and comparing concrete metrics before and after migration.

The practical contribution of this work is threefold. First, it provides a documented, reproducible migration process applicable to similar React-based platforms. Second, it produces a structured set of confirmed and challenged hypotheses, giving future practitioners a realistic picture of what microfrontend adoption actually delivers versus what is commonly assumed. Third, it identifies concrete implementation trade-offs and anti-patterns encountered during migration, offering actionable guidance beyond what current literature typically provides.

## A list of key currently consulted literature and literature


[1] 	M. Geers, Micro Frontends in Action, Shelter Island: NY: Manning Publications, 2020.

[2] 	L. Mezzalira, Building Micro-Frontends: Scaling Teams and Projects, Empowering Developers, Sebastopol: CA: O'Reilly Media , 2021.

[3] 	R. Casas, Practical Module Federation, Self-published, 2022.

[4] 	L. M. a. D. T. S. Peltonen, "Motivations, benefits, and issues for adopting Micro-Frontends: A Multivocal Literature Review," Information and Software Technology, vol. 126, 2021.

[5] 	M. F. Authors, "Module Federation Documentation," [Online]. Available: https://module-federation.io/guide/start/index.html. [Accessed 9 March 2025].

[6] 	N. developers, "Nx: Getting started," 2025. [Online]. Available: https://nx.dev/docs/getting-started/intro. [Accessed 9 March 2026].

[7] 	Google, "Introduction to Lighthouse," 2 June 2025. [Online]. Available: https://developer.chrome.com/docs/lighthouse/overview. [Accessed 9 March 2026].

[8] 	M. O. Source, "React Documentation," 5 December 2024. [Online]. Available: https://react.dev/learn. [Accessed 9 March 2026].

[9] 	A. D. Team, "Ant Design Documentation," 9 March 2026. [Online]. Available: https://ant.design. [Accessed 9 March 2026].

[10] 	I. F5, "NGINX documentatio," 2025. [Online]. Available: https://docs.nginx.com. [Accessed 9 March 2026].

[11] 	I. Docker, "Docker Documentation," [Online]. Available: https://docs.docker.com/get-started/. [Accessed 9 March 2026].

[12] 	Vercel, "Turborepo documentation," [Online]. Available: https://turborepo.dev/docs. [Accessed 9 March 2026].


## Content of the paper
    
    1	Introduction
    2	Review of existing research on microfrontend architectures
    2.1	Microfrontend architecture fundamentals
    2.2	Module federation and runtime integration
    2.3	Studies on frontend architecture migrations
    2.4	Performance measurement in web applications
    2.5	Monorepo management and build optimization
    2.6	Research gaps and contributions
    3	Case Study: eSUSTAV Platform
    3.1	Platform overview and context
    3.2	Current monolithic architecture
    3.2.1	Module structure and dependencies
    3.2.2	Build and deployment pipeline
    3.2.3	Shared libraries and components
    3.3	Identified bottlenecks and challenges
    3.4	Requirements for migration
    4	Research methodology
    4.1	Research design
    4.2	Baseline metrics collection
    4.2.1	Build performance metrics
    4.2.2	Bundle size analysis
    4.2.3	Runtime performance metrics
    4.2.4	Development workflow assessment
    4.2.5	Baseline Collection Protocol
    4.3	Measurement tools and environment
    4.4	Hypothesis testing framework
    4.5	Data collection protocol
    5	Microfrontend architecture design
    5.1	Architectural decision making
    5.1.1	Technology selection rationale
    5.1.2	Module granularity strategy
    5.1.3	Shared dependencies strategy
    5.2	Proposed architecture overview
    5.2.1	Shell application (host)
    5.2.2	Remote application (modules)
    5.2.3	Shared libraries structure
    5.3	Module federation configuration
    5.4	Routing and navigation strategy
    5.5	State management and cross-module communication
    5.6	Authentication and authorization flow
    6	Migration implementation
    6.1	Migration strategy and phases
    6.2	Nx monorepo setup
    6.3	Module federation configuration
    6.3.1	Host application setup
    6.3.2	Remote module configuration
    6.3.3	Shared dependencies management
    6.4	Module-by-module migration process
    6.4.1	eAKTIVNOSTI module migration process
    6.4.2	eINFO module migration process
    6.4.3	ePARTNERI module migration process
    6.4.4	eADMIN module migration process
    6.4.5	SUPRACH module migration process
    6.4.6	eIZBORI module migration process
    6.5	Build pipeline adaptation
    6.6	Deployment configuration
    7	Results
    7.1	Build performance results
    7.1.1	Full build time comparison
    7.1.2	Incremental build performance
    7.1.3	Affected build analysis
    7.1.4	Cache efficiency metrics
    7.2	Bundle size analysis
    7.2.1	Initial bundle size per module
    7.2.2	Shared dependencies impact
    7.2.3	Lazy loading effectiveness
    7.3	Runtime performance results
    7.3.1	Lighthouse performance scores
    7.3.2	First Contentful Paint (FCP) performance results
    7.3.3	Time to Interactive (TTI) performance results
    7.3.4	Largest Contentful Paint (LCP) performance results
    7.4	Deployment independence validation
    7.5	Development workflow efficiency
    7.5.1	Development workflow metrics
    7.5.2	Module Isolation Metrics
    7.6	Hypothesis validation summary
    8	Critical evaluation of hypothesis validation results
    8.1	Interpretation of results
    8.1.1	Confirmed hypotheses
    8.1.2	Partially confirmed hypotheses
    8.1.3	Rejected hypotheses
    8.2	Implementation challenges and solutions
    8.2.1	Technical challenges
    8.2.2	Learning curve and knowledge transfer
    8.2.3	Performance trade-offs
    8.3	Lessons learned and best practices
    8.4	Comparison with existing literature
    8.5	Threats to validity
    8.6	Practical recommendations
    8.7	Implications for similar projects
    9	Summary and future work
    9.1	Summary of contributions
    9.2	Research questions answered
    9.3	Limitations of the study
    9.4	Future work
    Conclusion 
