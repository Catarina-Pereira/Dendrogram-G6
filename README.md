# Dendrogram G6

Dendrogram G6 is a frontend prototype based on the [PHYLOViZ Web Platform](https://github.com/phyloviz/phyloviz-web-platform), a web-based tool for phylogenetic analysis and visualisation.

This project focuses on the development of an interactive component for the visualisation of phylogenetic trees using React, TypeScript and AntV G6.

The prototype uses local mock services, allowing the application to run independently without requiring the original backend services.

For more information about the original project:
- [PHYLOViZ](https://www.phyloviz.net/)
- [PHYLOViZ Web Platform](https://github.com/phyloviz/phyloviz-web-platform)

## Main Features

- Parsing of phylogenetic trees in Newick format.
- Interactive dendrogram visualisation.
- Dynamic expansion and collapse of tree.
- Customisation of node and edge representation.
- Interaction with complex tree structures.
- Independent frontend execution using mock services.

## Requirements

The first step is to install a Node.js, which includes npm
In the present study it was used Node.js `v18.19.1` and npm `v9.2.0`.

## Next step is to do the Setup installation as following:

Open a terminal and run: 
```bash
git clone https://github.com/Catarina-Pereira/Dendrogram-G6.git
cd Dendrogram-G6
npm ci
npm start
```

## After the initial compilation finishes open:

http://localhost:4200


## Environment configuration:

The repository already includes the .env file required by the application

- INITIAL_VISIBLE_NODES -> The initial number of visible nodes
- MAX_VISIBLE_NODES -> The maximum number of visible nodes
- SUBTREE_THRESHOLD -> Subtree collapse threshold
