---
title: Graph-M
type: research
description: Graph Theory in Medicine
research_mark: m
research_subtitle: Graph Theory in Medicine
---

## AI + Drug Networks

![Drug networks: synergy, graph learning, and adverse effects](drug-networks.webp)

Our research focuses on screening **synergistic drug combinations** and predicting **drug adverse effects**. As the number of candidate drugs grows, the number of possible two- and three-drug combinations increases rapidly, making exhaustive experimental validation costly. We therefore aim to prioritize combinations with synergistic potential. We also seek to identify potential adverse effects of new drugs and drug combinations before their widespread use in patients, providing clues for subsequent safety assessment.

In drug combination research, we use NLLSS to screen antifungal drug pairs and have experimentally validated the synergistic effects of some candidate combinations. MRHGNN integrates physicochemical drug features and known synergistic relationships to identify potential synergistic combinations. HyperSynergyX extends screening to three-drug combinations and uses knowledge graphs to generate mechanistic hypotheses for further validation. For adverse effects associated with drug co-administration, we propose MAEM-SSHIN and GCN-CSHIN to identify specific adverse effects potentially associated with drug pairs.

Our methodological framework organizes drug structural similarities, drug–target interactions, target–pathway associations, and known adverse effects into graph structures. For synergy screening, we employ semi-supervised graph learning to integrate drug properties and known synergistic relationships, and hypergraph representation learning to characterize interactions among multiple drugs. For combination adverse-effect prediction, we aggregate information about individual drugs through graph representation learning and use graph convolution to predict associations between drug pairs and specific adverse effects. We also retrieve relevant targets and pathways from knowledge graphs to provide clues for investigating potential synergy mechanisms.

## AI + Brain Disorder Diagnosis

![Brain disorder diagnosis: dynamic networks, topology, and **cross-site generalization**](brain-disorder-diagnosis.webp)

Our research focuses on complex organizational patterns of brain networks, abnormal functional connectivity, and their relationships with brain disorders. The brain is a complex system of interacting regions. Conventional brain network analysis primarily examines pairwise associations, making it difficult to fully characterize coordinated activity among multiple regions and its temporal evolution. In addition, inter-individual variability and differences across acquisition sites pose challenges to accurate disorder identification. We integrate graph theory, algebraic topology, and artificial intelligence to identify disease-related network structures from neuroimaging data, aiming to improve the accuracy, reliability, and interpretability of computer-aided brain disorder diagnosis.

In brain network modeling, we use **persistent homology** to characterize loops and cavities across multiple scales, extracting higher-order topological features that are difficult to capture through conventional functional connectivity analysis. We develop higher-order brain network learning methods, including Quadra-Brain, to characterize coordinated activity and organizational patterns among multiple brain regions, with applications to the identification of Alzheimer&#39;s disease, Parkinson&#39;s disease, and other brain disorders. In classification research, we employ signed graph neural networks to preserve positive and negative associations between brain regions, and hypergraph neural networks to capture higher-order interactions. We further investigate cross-site generalization in dynamic brain networks to reduce the influence of distributional differences across acquisition sites. We also study predictive uncertainty and reliability through selective prediction and abstention, enabling models to defer decisions on high-risk samples for subsequent human assessment.

Our methodological framework uses functional magnetic resonance imaging (fMRI) and other neuroimaging data to represent brain regions and their functional associations as graphs, hypergraphs, and simplicial complexes. We construct signed and time-varying higher-order brain networks from regional activity time series and their temporal variations, and use persistent homology to characterize multiscale organization and dynamic evolution. Graph neural networks, hypergraph neural networks, and neural diffusion methods are employed to learn disease-related representations, together with invariant learning and uncertainty estimation to improve generalization across populations and datasets and enhance predictive reliability. Through model interpretation and statistical analysis, we investigate key brain regions, functional connections, and higher-order interaction patterns associated with brain disorders, providing computational approaches for exploring potential neuroimaging biomarkers and understanding abnormal functional organization.
