# IEM
FBA analyses of gene perturbations related to inborn errors of metabolism (IEM)

WPS_IEM_figure2.ipynb contains the code to reproduce Figure 2 b,c,d. 
run_MOMA.ipynb contains code to run MOMA for a specific perturbation strength. 
flux_gene_expression_overlap.ipynb contains code to compute the overlap between flux values of a MOMA run and the experimentally derived DEGs.

input folder contains:
- Files for figure 2: supplementary_table_2.csv
- Files for MOMA simulations and gene expression - flux overlap computation: model files (iCEL1314_withUptakes.json), initial constraints (iCEL1314_uptake_constraints.csv), the ground state flux wiring (hang_collected_flux_values.csv), list of ugt genes in the model to be removed (ugt_in_model.csv), the list of genes that have been measured during WPS (WPS_genes.csv), TPM values as measured during WPS (WT_TPM.csv), the union of all DEGs for 9 complex I perturbation (union_of_DEGs_for_all_complexI.csv)

NOTE: run_MOMA.ipyn uses the Gurobi Optimizer. Running the simulation on a different solver can lead to slightly different but equally good solutions to be chosen. Using glpk instead of Gurobi lead to 28 out of 2,410 reactions to differ, none of which affected the comparison with experimental exchange reactions or the overlap depicted in figure 4.
