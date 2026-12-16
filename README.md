# Microplastic Benchtop Concentrator

## Overview

Microplastics in water are usually identified with Fourier transform infrared (FTIR) or Raman spectroscopy, but the particles have to be separated from a large volume of water before either instrument can be used. Current preparation methods are slow, rely on chemical reagents, and lose particles along the way. As a result, the preparation step limits how reliable the final measurement can be.

This project is the design of a **benchtop acoustic concentrator** that carries out that step. The instrument recirculates a 5 L water sample through a stainless steel chamber, where an ultrasonic standing wave at about 2 MHz traps the suspended microplastics. Afterward, the trapped particles are drained into a much smaller volume that is ready for cleanup and analysis.

**Course:** CE 404: Chemical Engineering Product Design, Fall 2026  
**Team:** Design Group 7, Topic 2: Pollution Reduction Products  
**Mentor:** [Dr. Paschalis Alexandridis](https://engineering.buffalo.edu/chemical-biological/people/faculty-directory/core.host.html/content/shared/engineering/chemical-biological/profiles/faculty/alexandridis-paschalis.detail.html), UB Distinguished Professor  
**Department:** Chemical and Biological Engineering, University at Buffalo

**[Read the final report (PDF)](Final%20Report/CE_404_Final_Report.pdf)**

![Schematic of the final concentrator design](Final%20Report/figures/phase2/zach_final_product.jpg)

*Final product schematic. The sample is pumped from a stirred tank through a heat exchanger and the acoustic chamber, then returned to the tank. The concentrated fraction drains into the collection vessel.*

## Team members

| Member | Led | Main areas of work |
|---|---|---|
| [Aymen Ahmad](https://www.linkedin.com/in/aymen-ahmad-cbe2027/) | Phase 3 | Existing testing workflows, customer needs and ranking, product recipe, materials and manufacturing operations, initial investment, financing, and fixed costs |
| [Kashfy Gazi](https://www.linkedin.com/in/kashfy-gazi-876048397/) ([GitHub](https://github.com/Kashfy)) | Phase 4 | Technical background, acoustic separation, spectroscopy, engineering specifications, Stage 3 concept selection, material and energy balances, market benchmarking, and pricing |
| Sebastian Hernandez | | Market research, change classification, novelty and protection strategies, societal and environmental considerations, and marketing |
| [Radi Imran](https://www.linkedin.com/in/radiimran/) | Phase 1 | Background research, project scope and stakeholders, manufacturing process description, and market size and demand |
| Zachary Paolini | | Global and regulatory context, competitor benchmarking, final design schematic, manufacturing equipment, process flow diagram, and component and variable cost estimates |
| [Gabriel Pin de Jesus](https://www.linkedin.com/in/gabrielpindejesus/) | Phase 2 | Sample preparation limitations, concept generation, Stage 2 screening, block flow diagram, scale-up analysis, financial models, and economic forecast |

## Project scope

The scope covers sample introduction, acoustic concentration, collection of the enriched fraction, transfer to analysis, and cleaning between samples. The concentrator only prepares the sample, so identification is still done on the FTIR or Raman instruments that a laboratory already owns. The intended users are environmental testing laboratories, drinking water and wastewater laboratories, government laboratories, and university research groups.

The project follows the product from the initial problem to a business decision. It covers the need, the customer requirements, the concept selection, the manufacturing plan, and the economics. This is a paper design, and no prototype has been built or tested.

## Key results

| Result | Value |
|---|---|
| Customer needs ranked | 12 |
| Engineering specifications | 7 |
| Selected concept | Continuous acoustic flow-through concentrator |
| Stage 3 weighted score | 89.0% |
| Planned production | 25 units per year |
| Assumed selling price | $14,000 per unit |
| Estimated variable cost | $3,475.73 per unit (midpoint) |
| Startup funding | $284,715 |
| Break-even point | 22 units per year, or 23 with updated costs and marketing |
| Simple payback | 3.43 years at 25 units per year |

**Recommendation:** Full commercialization is not recommended yet. Due to a break-even point that sits close to the planned production capacity, the business only works if nearly every unit is sold. Customer demand, supplier costs, and particle recovery all have to be confirmed first.

## What was done in each phase

### Phase 1: Background and product need

Phase 1 established why the product is needed. The report reviews how microplastics are sampled, prepared, and identified, as well as the regulations, existing commercial systems, and target market. Particle loss, contamination, long processing times, and poor reproducibility were identified as the main limitations, and these became the preliminary product requirements.

| Member | Contribution |
|---|---|
| Radi Imran (lead) | Coordinated tasks, schedule, and deadlines. Wrote the background and context of microplastics. |
| Kashfy Gazi | Covered FTIR and Raman spectroscopy, acoustic standing waves, particle behavior, and acoustofluidic separation. Assisted with technical figures, literature review, and report integration. |
| Aymen Ahmad | Researched existing microplastic testing systems and analytical workflows. |
| Zachary Paolini | Researched the global context of microplastic pollution, regulations, and current actions. |
| Gabriel Pin de Jesus | Researched current sample preparation methods and their limitations. |
| Sebastian Hernandez | Researched potential users and markets, commercial technologies, competitors, and alternative approaches. |

### Phase 2: Customer needs and concept selection

Phase 2 turned the problem into a design. Twelve customer needs were ranked and converted into seven measurable specifications. Afterward, four concepts were generated and compared with the Shimadzu MAP-100, a commercial preparation system used as the reference product.

| Concept | Stage 2 score | Stage 3 score |
|---|---|---|
| **A: Continuous acoustic flow-through** | 80.9% | **89.0%** |
| B: Dielectrophoretic | 51.8% | Not advanced |
| C: Acoustic with membrane filtration | 74.5% | 74.0% |
| D: Spiral inertial microfluidic | 89.1% | 86.0% |
| MAP-100 (reference) | 77.3% | 67.0% |

Concept A was selected for its recovery, concentration factor, and throughput. However, the margin over Concept D is small, and a one-point change in a single score could reverse the ranking. As a result, the spiral inertial concept remains the strongest alternative.

| Specification | Marginal target | Ideal target |
|---|---|---|
| Particle recovery | ≥ 70% | ≥ 90% |
| Enrichment factor | ≥ 10 | ≥ 100 |
| Throughput | ≥ 10 mL/min | ≥ 50 mL/min |
| Manual transfer steps | ≤ 2 | ≤ 1 |
| Matrix recovery ratio | ≥ 75% | ≥ 90% |
| Hands-on time per 1 L sample | ≤ 15 min | ≤ 5 min |
| Equipment cost | ≤ $14,000 | ≤ $7,000 |

These are design targets based on literature and planning assumptions. They are not measured performance.

| Member | Contribution |
|---|---|
| Gabriel Pin de Jesus (lead) | Coordinated deadlines, report integration, and the presentation. Generated the concepts and completed the Stage 2 screening. |
| Aymen Ahmad | Developed the customer needs assessment and ranked the needs. |
| Radi Imran | Defined the project scope and identified the stakeholders, users, and their workflows. |
| Kashfy Gazi | Converted the ranked needs into engineering specifications. Performed the Stage 3 analysis and final concept selection. |
| Zachary Paolini | Benchmarked competing products and identified the reference product. Developed the final product description and schematic. |
| Sebastian Hernandez | Classified the product as a sustaining or disruptive change. Evaluated its societal and environmental impacts, novelty, and protection strategies. |

### Phase 3: Manufacturing plan

Phase 3 covers how the concentrator would be built. The chamber and reflector are machined from SS316L stainless steel, and the remaining components are purchased and assembled. The report includes a bill of materials, a block flow diagram, a process flow diagram, material and energy balances, equipment requirements, waste management, and scale-up challenges.

Each unit needs about 1.17 kg of steel stock, and at least 0.165 kg of it becomes scrap. This gives a material yield of at most 85.9%. Testing and rinsing also require about 6 L of distilled water per unit.

![Manufacturing block flow diagram](Final%20Report/figures/phase3/Figure_2.png)

| Member | Contribution |
|---|---|
| Aymen Ahmad (lead) | Coordinated deadlines and report organization. Developed the introduction, product recipe, bill of materials, and manufacturing operations. |
| Radi Imran | Developed the manufacturing process description and operating procedures, and the technical discussion behind the block flow diagram. |
| Kashfy Gazi | Developed the process flow diagram discussion, including the material and energy balances. Evaluated recycles, waste streams, and waste management. |
| Zachary Paolini | Specified the main manufacturing equipment and prepared the process flow diagram. |
| Gabriel Pin de Jesus | Developed the block flow diagram and evaluated the feasibility of scaling up production. |
| Sebastian Hernandez | Evaluated the societal and environmental considerations of manufacturing and prepared the summary. |

### Phase 4: Market and economics

Phase 4 evaluated whether the product could be sold at a profit. Three annual sales scenarios were compared at an assumed price of $14,000 per unit. Only the highest scenario makes a profit, since the fixed costs of $229,589 per year stay the same no matter how many units are sold.

| First-year baseline | 5 units | 15 units | 25 units |
|---|---|---|---|
| Revenue | $70,000 | $210,000 | $350,000 |
| Variable costs | $17,348 | $52,043 | $86,738 |
| Fixed expenses | $229,589 | $229,589 | $229,589 |
| **Profit before tax** | **-$176,937** | **-$71,632** | **$33,674** |

With the updated unit cost and a $10,000 marketing budget included, the first-year profit at 25 units falls to about $23,518.

![Baseline cumulative cash flow over 10 years](Final%20Report/figures/phase4/figure2.png)

| Member | Contribution |
|---|---|
| Kashfy Gazi (lead) | Coordinated the phase. Completed the market benchmarking and pricing. |
| Radi Imran | Analyzed the market size and demand. |
| Sebastian Hernandez | Developed the marketing strategy. |
| Aymen Ahmad | Estimated the initial investment, financing, and fixed costs. |
| Zachary Paolini | Estimated the component and variable costs. |
| Gabriel Pin de Jesus | Built the financial models and economic forecast. |

### Final report

The final report combines all four phases into one document that runs from the global context to the recommendation. The original calculations and evaluation results were kept, while the sections were reorganized and the supporting figures and tables were moved into two appendices. It also adds the updated cost and marketing case that raises the break-even point from 22 to 23 units per year. All six members contributed, and the sections follow the areas of work listed under [Team members](#team-members).

## Limitations and next steps

The recovery, enrichment, and throughput values come from published work on similar acoustic devices, and they have not been demonstrated for this design. The customer needs were drawn from literature instead of interviews, and the costs are early estimates without vendor quotes. Due to these gaps, the next steps are to build and test a prototype, confirm demand with laboratories, and obtain supplier quotes before revisiting the investment decision.

## Repository contents

| Folder | Contents |
|---|---|
| [`Final Report`](Final%20Report) | [PDF](Final%20Report/CE_404_Final_Report.pdf), LaTeX source, and figures |
| [`Phase 1`](Phase%201) | [PDF](Phase%201/CE_404_Product_Design_Phase_1_Report.pdf), LaTeX source, and figures |
| [`Phase 2`](Phase%202) | [PDF](Phase%202/CE_407_Product_Design_Phase_2.pdf), LaTeX source, and figures |
| [`Phase 3`](Phase%203) | [PDF](Phase%203/CE_407_Product_Design_Phase_3.pdf), LaTeX source, and figures |
| [`Phase 4`](Phase%204) | [PDF](Phase%204/CE_404_Product_Design_Phase_4.pdf), LaTeX source, and figures |

To rebuild a report, upload its folder to Overleaf and compile `main.tex`. The final report loads `fontspec` and Times New Roman, so it needs XeLaTeX or LuaLaTeX.

## References and figures

Each report has its own bibliography in `references.bib`. Some figures in the reports come from published papers and manufacturer material, and their sources are cited in the captions.
