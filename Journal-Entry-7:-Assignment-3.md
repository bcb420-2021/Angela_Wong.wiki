# Objective:

Take the ranked data that was created in Assignment #2 and perform non-thresholded pathway analysis. Summarize and visualize your results using Cytoscape and the Enrichment map pipeline.

[Link to assignment HTML page](https://github.com/bcb420-2021/Angela_Wong/blob/main/A3_AngelaWong.html)

# Procedure:

- Conduct non-thresholded gene set enrichment analysis using the ranked set of genes from Assignment #2
- Using results from non-thresholded gene set enrichment analysis visualize results in Cytoscape
- Answer interpretation questions and post-analysis question

# Results:

## Technical Difficulties:

### Cytoscape:

For a long time, I could not launch the cytoscape application on my computer. I didn't know why because I had made sure that Java 11, the required Java version for cytoscape, was installed and set correctly. I kept getting the same error statement in the [output.log](https://github.com/bcb420-2021/Angela_Wong/blob/main/A3_figures/cytoscape_output_log.png) and could not think of any reason that was causing this problem aside from the wrong Java version. I tried uninstalling and re-installing the app many times, including an older version of cytoscape, which crashed on the installation screen. I could not open the app through clicking the icon or through terminal by running `./cytoscape.sh`. I found the [troubleshooting page](https://cytoscape.org/troubleshooting.html) from the cytoscape website and followed the steps to try to locate the problem. The [error message](https://github.com/bcb420-2021/Angela_Wong/blob/main/A3_figures/mac_sh_report.jpeg) that resulted indicated that it was my operating system that was preventing the application from opening. Although my OS was up to date and higher than 10.11 (the minimum version required from cytoscape), the issue persisted. So, after exhausting my options, I decided to finish what I can without using Cytoscape and maybe, during that time, it would work later. After finishing all of what I could, I still could not figure out what the problem was and how to fix it. The search results from Google also did little to mediate the situation. At this point, I was about to give up, so I emailed the professor for help. Professor Isserlin gave me some suggestions and advised that I post my problem to the dev helpdesk. Before I did that, I tried one last time to open the app through terminal, and for some reason, it worked.

### EnrichmentMap App

After I could properly open cytoscape, the app was not as stable as I hoped. I am not sure of the reason for this, but the app would freeze and sometimes crash from time to time. When I was using the EnrichmentMap App following the steps from the EnrichmentMap pipeline, I kept getting an error that said "None of the genes in the rank file are found in the expression file". All my inputs and the input's file format matched the ones in the pipeline, so I had no idea what was wrong. I searched the dev helpdesk to see if anyone had the same issue, and there was one post that mentioned this error. The author later solved the problem by replacing the rank file generated from GSEA analysis with her "own" pre ranked file. Assuming that this "own file" was equivalent to the file generated from the data in Assignment 2, I used my ranked_genes.rnk file instead of the GSEA generated rank file. This passed without any errors. However, the results were very distorted and the number of nodes I got was suspiciously low (94 out of more than 5000). The error persisted no matter what file I put in (I tried multiple different GSEA analysis files I generated from my data). The only way to avoid getting an error was to either replace the rank file or not include a rank file. I tried to not include the rank file, but the number of nodes I got were actually even less. Although I knew from the start that using this data would give me wrong results, I decided it was better than nothing and included it in my assignment. However, as I worked through the later parts of the assignment, the graphs looked increasingly wrong, especially the collapsed network graph, which only had two edges connecting three nodes, only one node was coloured, and the rest of the nodes were grey and scattered. From Professor Isserlin's reply to the person in the dev helpdesk, the problem could be an issue with quotations being added to the symbols in the rank file; however, none of the files I inputted used Excel, and after roughly looking through the text files, I did not see any problem with the symbols. At the end, the data became almost not useable and the post analysis results were very weird. This problem remains unsolved even after I finished my assignment. 

# Conclusion and Outlook:

- One thing I did not do was use the new GMT file I generated from a re-run. Although I am not sure if that was the cause of the problem, it could have caused something to go wrong in the GSEA analysis and consequently generate a wrong rank file. Ask about the EnrichmentMap error if it persists even after trying with new GMT file.
- Always check dependencies before running a program