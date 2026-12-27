---
# Leave the homepage title empty to use the site title
title: ""
date: 2022-10-24
type: landing

design:
  # Default section spacing
  spacing: "6rem"

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
      text: ""
      # Show a call-to-action button under your biography? (optional)
      button:
        text: Download CV
        url: uploads/resume.pdf
    design:
      css_class: dark
      background:
        color: black
        image:
          # Add your image background to `assets/media/`.
          filename: endless-constellation.svg
          filters:
            brightness: 1.0
          size: cover
          position: center
          parallax: false
  - block: markdown
    content:
      title: '📚 My Research'
      subtitle: ''
      text: |-
        I am working in the field of randomly fluctuating interfaces, which arises naturally in the context of coexistence of two homogeneous phases and is studied in a variety of statistical mechanics models.\
        <img align="right" width="250" height="300" src="GFF_per_github.png">I am currently working on the Gaussian free field in random environment. 
        
        Please feel free to get in touch for potential collaborations 😃
    design:
      columns: '1'
  - block: markdown
    id: papers
    content:
      title: '📄 Papers (as of August 2026)'
      subtitle: ''
      text: |-
        - (2026) A. Chiarini, E. Pasqui. "Hard wall repulsion for the discrete Guassian free field in random environment on Z^d, d≥3", [Probab. Theory Relat. Fields](https://doi.org/10.1007/s00440-026-01529-2) 
  - block: markdown
    id: travels
    content:
      title: '🧳 Contributions and travel (as of August 2026)'
      subtitle: ''
      text: |-
        
        - November 2026. Talk "Hard wall repulsion for the supercritical discrete Gaussian free field in random environment", LiBERA On-line Seminars, on-line. 
        - June 2026. Talk "Hard wall repulsion for the discrete Gaussian free field in random environment in supercritical dimension", 45th Conference on Stochastic Processes and their Applications, Cornell University, Ithaca, New York.
        - June 2026. Talk "Hard wall repulsion for the discrete Gaussian free field in random environment in supercritical dimension", 5th Italian Meeting on Probability and Mathematical Statistics, University of Palermo, Italy. 
        - March 2026. Talk "Hard wall repulsion for the supercritical discrete Gaussian free field in random environment", Hong Kong University of Sciences and Technology, Hong Kong.
        - January 2026. Talk "Effect of bond disorder on the supercritical discrete Gaussian free field", Graduate Seminar, University of Padua, Italy.
        - January 2026. Talk "Hard wall repulsion for the supercritical discrete Gaussian free field in random environment", Winter school "Random walks: applications and interactions", CIRM, Marseille, France.
        - November 2025. Talk "Extremes and hard wall repulsion for the Gaussian free field in random environment on Z^d, d≥3", Probability reading group, King's College London, London, UK.
        - November 2025. Talk "Hard wall repulsion for the discrete Gaussian free field in random environment on Z^d, d≥3", Bloomsbury Probability Seminar, University College London, London, UK.
        - May 2025. Talk "Hard Wall event for the Gaussian free field in random environment on Z^d with d≥3", University of Padua, Italy.
        - February 2025. Poster at the Winter school on Statistical Mechanics, Nonequilibrium Processes and Probability, Sapienza University of Rome, Italy.
        - September 2024. Poster at Particle Systems and PDE’s XII, University of Trieste, Italy.
        - June 2024. Poster at Workshop on Probabilistic Field Theories, Aalto University, Espoo, Finland.
        - February 2024. Seminars on Activated Random Walks, Internal DLA and the Oil And Water model, University of Padua, Italy. 
      #  - June 30-July 4, 2025. [Random Geometric Structures and Statistical Physics workshop](https://sites.google.com/view/random-geometric-structures/home?pli=1), Sapienza University of Rome, Italy (as part of the audience).
      #
      #  Some more past travels
      #  - April 11, 2025. A Spring Day in Probability and Statistical Physics, University of Florence, Italy.
      #  - September 23-27, 2024. Long-range phenomena in Percolation, University of Cologne, Germany.
      #  - September 18-20, 2024. Large scale behaviour of interacting diffusions: from stochastic control to functional inequalities, University of Padua, Italy.
      #  - April 19, 2024. A Spring Day in Probability and Statistical Physics, University of Florence, Italy.
      #  - June 10-14, 2024. 4th Italian Meeting on Probability and Mathematical Statistics, Sapienza University of Rome, Italy.
    
#  - block: markdown
#    id: travels
#    content:
#      title: ''
#      subtitle: ''
#      text: |-
#       _"I sill feel deep down within me that I want to do something impossible, something difficult, something hard. That is my soul speaking to me, my growth challenging me, my potential screaming at me that it is not being utilised. I want to dig deep inside of me and go and be great. I want to utilise that potential, to reach those goals of mine. I'm like a slingshot that's getting pulled back, and I'm getting stretched and stretched and stretched, and I'm ready to fire. There's an intensity inside of me that I have no outlet to pour into, and I want to start pouring: into my running, my writing, my speaking. I want to be a writer, a motivational speaker and a runner, but I don't want to just be that: I want to be great at that."_
#    design:
#      columns: '1'
#  - block: collection
#    id: papers
#    content:
#      title: Featured Publications
#      filters:
#        folders:
#          - publication
#        featured_only: true
#    design:
#      view: article-grid
#      columns: 2
#  - block: collection
#    content:
#      title: Recent Publications
#      text: ""
#      filters:
#        folders:
#          - publication
#        exclude_featured: false
#    design:
#      view: citation
#  - block: collection
#    id: talks
#    content:
#      title: Recent & Upcoming Talks
#      filters:
#        folders:
#          - event
#    design:
#      view: article-grid
#      columns: 1
#  - block: collection
#    id: travels
#    content:
#      title: Upcoming travels (as of May 2025)
#      filters:
#        folders:
#          - travel_upcoming
#    design:
#      view: article-grid
#      columns: 1
#  - block: collection
#    id: news
#    content:
#      title: Recent News
#      subtitle: ''
#      text: ''
#      # Page type to display. E.g. post, talk, publication...
#      page_type: post
#      # Choose how many pages you would like to display (0 = all pages)
#      count: 5
#      # Filter on criteria
#      filters:
#        author: ""
#        category: ""
#        tag: ""
#        exclude_featured: false
#        exclude_future: false
#        exclude_past: false
#        publication_type: ""
#      # Choose how many pages you would like to offset by
#      offset: 0
#      # Page order: descending (desc) or ascending (asc) date.
#      order: desc
#    design:
#      # Choose a layout view
#      view: date-title-summary
#      # Reduce spacing
#      spacing:
#        padding: [0, 0, 0, 0]
#  - block: cta-card
#    demo: true # Only display this section in the Hugo Blox Builder demo site
#    content:
#      title: 👉 Build your own academic website like this
#      text: |-
#        This site is generated by Hugo Blox Builder - the FREE, Hugo-based open source website builder trusted by 250,000+ academics like you.
#
#        <a class="github-button" href="https://github.com/HugoBlox/hugo-blox-builder" data-color-scheme="no-preference: light; light: light; dark: dark;" data-icon="octicon-star" data-size="large" data-show-count="true" aria-label="Star HugoBlox/hugo-blox-builder on GitHub">Star</a>
#
#        Easily build anything with blocks - no-code required!
#        
#        From landing pages, second brains, and courses to academic resumés, conferences, and tech blogs.
#      button:
#        text: Get Started
#        url: https://hugoblox.com/templates/
#    design:
#      card:
#        # Card background color (CSS class)
#        css_class: "bg-primary-700"
#        css_style: ""
---
