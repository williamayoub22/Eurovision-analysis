# Eurovision: who votes for whom, and what do winners sing about?

**[Open the illustrated project book (PDF)](pdf/A%20Needle%20in%20a%20Data%20Haystack%20-%20Final%20Project%20-%20Eurovision%20Analysis.pdf)** · [Browse the charts](results/graph_outputs/) · [Explore the Python code](code/)

Imagine two countries both give 12 points to the same song. Do they have similar taste? Maybe. But if nearly everyone loved that song, those two votes tell us very little about the pair.

For this team project, we looked for patterns that repeat across Eurovision contests. We asked which countries tend to reward the same entries, whether viewers and professional juries agree, and which themes appear most often in winning songs.

## 1. Which countries vote alike?

We compared votes in the **2004–2026 finals** in two ways:

| Question | How we answered it |
|---|---|
| Who tends to like the same entries? | We counted how often each country had a chance to vote for another. Then we checked whether it gave that country more or fewer points than other voters usually did. |
| Who tends to exchange points? | We drew a line between countries that gave each other points and looked for groups with stronger connections inside the group. |

The difference matters. Two countries could both regularly support Sweden without ever giving each other a point.

![Network of Eurovision votes from 2004 to 2026. The three colors show groups found by following the points exchanged between countries.](results/graph_outputs/voting_blocs_network_comparison/voting_blocs_network_comparison_full.png)

**How to read the picture:** Each dot represents a country. Follow the lines from Iceland to Norway and Sweden. All three belong to the blue group, one of three groups the analysis found among 47 countries. The colors describe voting patterns. The votes alone cannot tell us why someone chose a song.

[Compare countries with similar tastes](results/voting_blocs/outputs/voting_blocs_similarity_clustering_report.md) · [See how the network was built](results/voting_blocs/outputs/voting_blocs_graph_report.md)

## 2. Did viewers favor their group more than juries did?

For the **2016–2021 finals**, we could compare viewer votes with jury scores separately. We looked at 3,125 cases where one country could award points to another. The 2020 contest was cancelled.

**The answer depended on the group.** Here are two examples. Each number is the average score given by one member of the group to another, including zeroes.

| Countries grouped by similar voting patterns | Viewers | Juries |
|---|---:|---:|
| Australia, Denmark, Estonia, Finland, Iceland, Norway, Sweden and the UK | **4.45** | 3.24 |
| Austria, Belgium, France, Germany, the Netherlands and Switzerland | 3.26 | **4.18** |

Across all the groups, we found no clear evidence that viewers consistently favored fellow members more than juries did. The examples show why a single average can hide meaningful differences.

[See all nine groups](results/voting_blocs/outputs/voting_blocs_inference_by_bloc.csv) · [Read how we tested the result](results/voting_blocs/outputs/voting_blocs_inference_report.md)

## 3. What do winning songs have in common?

We used a language model to choose one main theme for each song from ten possibilities. For example, a song about getting over a breakup might fit both *heartbreak* and *hope*. The chart counts it once, under the theme the model rated highest.

| Main theme | All 1,795 songs | 71 winning songs |
|---|---:|---:|
| Party or celebration | 833 (46.4%) | 36 (50.7%) |
| Love | 381 (21.2%) | 22 (31.0%) |
| Hope | 122 (6.8%) | 4 (5.6%) |

**Party songs were the most common in both columns.** Love stood out for a different reason: it accounted for about one in five entries, but nearly one in three winners. These are estimates based on lyrics. They leave out the music, staging and performance, so they cannot tell a songwriter how to win.

[Compare all ten themes visually](results/graph_outputs/theme_pie_comparison.png) · [Look up an individual song](code/theme_clustering/bert%20model/theme_predictions.csv)

## Explore the project

| File or folder | What you’ll find |
|---|---|
| [Project book](pdf/A%20Needle%20in%20a%20Data%20Haystack%20-%20Final%20Project%20-%20Eurovision%20Analysis.pdf) | The full study, with diagrams, examples and conclusions. |
| [Voting records](code/dataset/) | Tables showing who gave points to whom, in which year and how many. |
| [Voting analysis](code/voting_blocs/) | Python scripts that compare countries, separate jury and viewer votes, and test predictions. |
| [Song analysis](code/theme_clustering/) | The scripts that assign themes to songs and compare winners with the other entries. |
| [Detailed results](results/voting_blocs/outputs/) | Charts, tables and reports for each question, including the years covered by each test. |

<details>
<summary>Recreate the song chart with Python</summary>

From the repository root, run:

```bash
python -m pip install pandas matplotlib
python code/theme_clustering/theme_pie_comparison.py
```

The script reads the included theme labels and writes `code/graph_outputs/theme_pie_comparison.png`. The [saved chart](results/graph_outputs/theme_pie_comparison.png) is available without installing anything.

For the broader study, [run_pipeline.py](code/run_pipeline.py) lists the steps in order. The full analysis requires an additional song dataset (`code/dataset/eurovision_enriched2.csv`). Recreating the original theme labels also requires a separate lyrics file. Neither input is included here.

</details>
