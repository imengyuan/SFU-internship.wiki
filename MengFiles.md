# MengFiles: Results for the manuscript

## Figure files
These are original files of all my figures for the manuscript. There might be overlaps with files from other folders.

```shell
├── Bark RNASeq manuscript0924.docx #very immature draft
├── Bark RNASeq tables\&figures0924.docx #tables&figures
├── C2 F1-UP DE based results #annotation based keyword/pfam search, C2-F1UP
├── Search through Annotation results #annotation based keyword/pfam search
├── DE overall heatmaps #genes_vs_samples_heatmap C1 to C5
├── edgR results\for making graphs #for making venn diagram
├── figures from other papers #for trying similar ones
├── KEGG pathway transcripts #transcripts in kegg pathways
├── KEGG result #distribution of metabolism
├── pairwise heatmaps #F1-F2, F1-F3, F1-F4
└── Venn graph #the pdf of Venn diagrams
```

```
├── F1-F4.common.terms.txt
├── F1 Pathway.odt
├── Figures file
│   ├── Bark RNASeq manuscript0924.docx
│   ├── Bark RNASeq tables&figures0924.docx
│   ├── C2 F1-UP DE based results
│   │   ├── alkaloid.P0.001_C2.F1-UP.TMM.EXPR.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   │   ├── all-phloem.P0.001_C2.F1-UP.TMM.EXPR.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   │   ├── PF00067.P0.001_C2.F1-UP.TMM.EXPR.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   │   ├── PF00249.P0.001_C2.F1-UP.TMM.EXPR.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   │   ├── PF01397-terpene.P0.001_C2.F1-UP.TMM.EXPR.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   │   ├── transmembrane_transporter.F1_vs_F3.P0.001_C2.F1-UP.GOseq.enriched.TMM.EXPR.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   │   └── WRKY.P0.001_C2.F1-UP.TMM.EXPR.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   ├── DE overall heatmaps
│   │   ├── diffExpr.P0.001_C1.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   │   ├── diffExpr.P0.001_C2.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   │   ├── diffExpr.P0.001_C3.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   │   ├── diffExpr.P0.001_C4.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   │   └── diffExpr.P0.001_C5.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   ├── edgR results for making graphs
│   │   ├── C2.F1-UP&F4-UP.subset
│   │   │   ├── 1302.common.transcript.in.3comparisons.txt
│   │   │   ├── C2.152.F1-F4.shared.transcript.txt
│   │   │   ├── F1_vs_F2.P0.001_C2.F1-UP.transcript.list
│   │   │   ├── F1_vs_F3.P0.001_C2.F1-UP.transcript.list
│   │   │   ├── F1_vs_F4.P0.001_C2.F1-UP.transcript.list
│   │   │   ├── F2_vs_F4.P0.001_C2.F4-UP.transcript.list
│   │   │   ├── F3_vs_F4.P0.001_C2.F4-UP.transcript.list
│   │   │   ├── trans.isoform.counts.matrix.F1_vs_F2.edgeR.DE_results.P0.001_C2.F1-UP.subset
│   │   │   ├── trans.isoform.counts.matrix.F1_vs_F3.edgeR.DE_results.P0.001_C2.F1-UP.subset
│   │   │   ├── trans.isoform.counts.matrix.F1_vs_F4.edgeR.DE_results.P0.001_C2.F1-UP.subset
│   │   │   ├── trans.isoform.counts.matrix.F2_vs_F4.edgeR.DE_results.P0.001_C2.F4-UP.subset
│   │   │   └── trans.isoform.counts.matrix.F3_vs_F4.edgeR.DE_results.P0.001_C2.F4-UP.subset
│   │   ├── C5.F1-UP&F4-UP.subset
│   │   │   ├── 204.common.transcript.in.3comparisons.txt
│   │   │   ├── C5.10.F1-F4.shared.transcript.txt
│   │   │   ├── F1_vs_F2.P0.001_C5.F1-UP.transcript.list
│   │   │   ├── F1_vs_F3.P0.001_C5.F1-UP.transcript.list
│   │   │   ├── F1_vs_F4.P0.001_C5.F1-UP.transcript.list
│   │   │   ├── F2_vs_F4.P0.001_C5.F4-UP.transcript.list
│   │   │   ├── F3_vs_F4.P0.001_C5.F4-UP.transcript.list
│   │   │   ├── get.C5.transcript.sh
│   │   │   ├── trans.isoform.counts.matrix.F1_vs_F2.edgeR.DE_results.P0.001_C5.F1-UP.subset
│   │   │   ├── trans.isoform.counts.matrix.F1_vs_F3.edgeR.DE_results.P0.001_C5.F1-UP.subset
│   │   │   ├── trans.isoform.counts.matrix.F1_vs_F4.edgeR.DE_results.P0.001_C5.F1-UP.subset
│   │   │   ├── trans.isoform.counts.matrix.F2_vs_F4.edgeR.DE_results.P0.001_C5.F4-UP.subset
│   │   │   └── trans.isoform.counts.matrix.F3_vs_F4.edgeR.DE_results.P0.001_C5.F4-UP.subset
│   │   ├── C5.GO.enriched(need filter)
│   │   │   ├── 100.C5.GO.shared.3comparisons.txt
│   │   │   ├── 39.C5.GO.F1-F4.shared.txt
│   │   │   ├── filtered_numDEInCat_1.F1_vs_F2.P0.001_C5.F1-UP.list
│   │   │   ├── filtered_numDEInCat_1.F1_vs_F3.P0.001_C5.F1-UP.list
│   │   │   ├── filtered_numDEInCat_1.F1_vs_F4.P0.001_C5.F1-UP.list
│   │   │   ├── filtered_numDEInCat_1.F2_vs_F4.P0.001_C5.F4-UP.list
│   │   │   ├── filtered_numDEInCat_1.F3_vs_F4.P0.001_C5.F4-UP.list
│   │   │   ├── filter.GO.sh
│   │   │   ├── filter.GO.sh.out
│   │   │   ├── filter.GO.sh.out.new
│   │   │   ├── filter_GO_terms.py
│   │   │   ├── trans.isoform.counts.matrix.F1_vs_F2.edgeR.DE_results.P0.001_C5.F1-UP.subset.GOseq.enriched
│   │   │   ├── trans.isoform.counts.matrix.F1_vs_F3.edgeR.DE_results.P0.001_C5.F1-UP.subset.GOseq.enriched
│   │   │   ├── trans.isoform.counts.matrix.F1_vs_F4.edgeR.DE_results.P0.001_C5.F1-UP.subset.GOseq.enriched
│   │   │   ├── trans.isoform.counts.matrix.F2_vs_F4.edgeR.DE_results.P0.001_C5.F4-UP.subset.GOseq.enriched
│   │   │   └── trans.isoform.counts.matrix.F3_vs_F4.edgeR.DE_results.P0.001_C5.F4-UP.subset.GOseq.enriched
│   │   ├── trans.isoform.counts.matrix.F1_vs_F3.edgeR.DE_results.P0.001_C2.F1-UP.subset.GOseq.enriched
│   │   └── UC1UC2400Transcriptome.okay.aa
│   ├── figures from other papers
│   │   ├── Screen Shot 2018-09-17 at 3.47.14 PM.png
│   │   ├── Screen Shot 2018-09-17 at 3.48.03 PM.png
│   │   ├── Screen Shot 2018-09-17 at 3.49.53 PM.png
│   │   ├── Screen Shot 2018-09-17 at 3.57.19 PM.png
│   │   ├── Screen Shot 2018-09-18 at 8.58.21 PM.png
│   │   └── Screen Shot 2018-09-18 at 8.58.52 PM.png
│   ├── KEGG pathway transcripts
│   │   ├── salt.drought.stress.transcript.TMM.EXPR.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   │   └── wax.biosynthesis.transcript.TMM.EXPR.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   ├── KEGG result
│   │   ├── C2_kegg_metabolism.png
│   │   └── kegg_graph.xlsx
│   ├── pairwise heatmaps
│   │   ├── F1F2-diffExpr.P0.001_C2.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   │   ├── F1F3-diffExpr.P0.001_C2.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   │   └── F1F4-diffExpr.P0.001_C2.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   ├── Search through Annotation results
│   │   ├── all.phloem.transcript.TMM.EXPR.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   │   ├── bark_storage_protein.transcript.TMM.EXPR.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   │   ├── PF00067-cyp.transcript.TMM.EXPR.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   │   └── PF00249-myb.transcript.TMM.EXPR.matrix.log2.centered.genes_vs_samples_heatmap.pdf
│   └── Venn graph
│       ├── C2 4circle transcripts.png
│       ├── C2 F1 unique transcripts.png
│       ├── C5 4circle transcripts.png
│       ├── C5 F1 unique transcripts.png
│       ├── C5 GO F1-F4 shared.png
│       ├── C5 GO F1 unique.png
│       └── old
│           ├── C2.F1-F4.common.terms.png
│           ├── trans.F1_vs_F234.C2.F1-UP.png
│           ├── trans.F1_vs_F234.C3.F1-UP.png
│           ├── trans.F1_vs_F234.C4.F1-UP.png
│           ├── venn2.png
│           ├── venn3.png
│           └── venn.png
├── filter.script.sh
├── get.transcripts.sh~
├── Heatmap Pathways.pptx
├── KEGG_figure
│   ├── antibiotics.png
│   ├── Cutin, suberine and wax biosynthesis.png
│   ├── flavonoid_biosynthesis.png
│   ├── flavonoid.png
│   ├── limonene.png
│   ├── monoterpenoid.png
│   ├── phenylpropanoid.png
│   ├── terpenoid backbone.png
│   └── terpenoid.png
├── Meng results
│   └── WRC_F1_table&figure.odt
├── script_notes
├── tmp.txt

```

