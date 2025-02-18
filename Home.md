Welcome to the Research-Analysis-of-prescription-Drug wiki!

# Research Objective

The United States **leads** globally in total drug expenditures and is expected to remain among the top spenders through 2027 [1]. The rate of growth of drug expenditures in the US has also been increasing over the past few years [2] and is a substantial portion of household healthcare expenditures [3]. There are broad trends for the increased drug expenditure, including new and innovative drugs that are expensive [2] and increasing complex medical conditions and the demand for pharmaceutical interventions [4]. Additionally, unavailability of generic alternatives and the use of higher cost branded drugs [5], and geographic variations in prescription patterns and drug prices [5-6]. 
Effective management and control of drug expenditures requires the implementation of multiple policy interventions that can target specific drug expenditure patterns. However, existing literature has primarily revealed broad trends in drug expenditures, offering limited insights for shaping precise and targeted policy decisions. This study addresses the gap by introducing a utility-based pattern extraction algorithm designed to identify a variety of high-utility drug expenditure patterns that consider multiple variables and allows for the design of more targeted policy interventions. Additionally, this research will also delve into the socio-demographic factors influencing drug and household healthcare expenditures to further inform policy decisions and the formulation of impactful policies.

# Methods

Using Medicare Part D dataset, Research adopts the design science research methodology to build utility-based clustering models for identifying high utility patterns. Specifically, we design and evaluate clustering algorithms modified to optimize a combination of technical and business metrics including within-cluster and between-cluster distances, total drug costs, and the number of unique drugs within each cluster such that the identified patterns are both technically valid and yield substantial business benefits.

# Key Findings

* Sixteen cluster patterns using four different configurations were developed by modifying k-means clustering algorithms to optimize technical and business metrics. The patterns generated help identify several different business insights into drug expenditure patterns.
* A significant portion (68%) of medications is relatively inexpensive across common and specialized treatments. 
* The analysis of clusters based on the log of entropy of drugs versus the log of total drug cost(Figure1,Table1) reveals that the most impactful clusters have low entropy and high total drug cost, indicating strong potential for cost savings. 
* The M6-0 cluster, with only two unique drugs—Asfotase Alfa and Golodirsen—accounts for $3 million in drug costs. These drugs are used for rare diseases such as hypophosphatasia and Duchenne muscular dystrophy, which have high associated costs, suggesting a targeted area for savings. 
* The M6-3 cluster encompasses drugs for chronic and serious illnesses, including diabetes (type 2), cardiovascular risk reduction, and glaucoma. Managing costs in this cluster could yield significant financial benefits due to the ongoing and critical nature of the treatments involved.
* We identified 44 drugs that are highly prescribed but vary significantly in cost across regions. This pattern needs further analysis on brand name and disease associated. 
* Drugs with high costs and low usage may signify treatments for rare diseases, while those with high usage and high cost demonstrate potential for cost reduction strategies. 
* Drugs with average number of claims, drug cost, and day supply, need to be further investigated to understand their usage pattern and potential impact on healthcare costs.

## Contributors
- **Vinmathi Iyappan**
- **Dr. Surendra Sarnikar**


## Contact
📧 **Email:** [vinmathi.iyappan@gmail.com](mailto:vinmathi.iyappan@gmail.com)  
🔗 **LinkedIn:** [Vinmathi-iyappan](https://linkedin.com/in//vinmathi-iyappan/)  
🖥 **GitHub:** [Vinmathiiyappan](https://github.com/Vinmathiiyappan)



