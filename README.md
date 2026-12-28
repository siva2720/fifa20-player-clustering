# FIFA 20 player clustering

How much can 29 individual football skills tell us about a player's role? I analysed 18,278 FIFA 20 Career Mode players, then grouped 16,242 outfield players without using their position, overall rating or wage. Goalkeepers are analysed separately.

[Open the notebook with results](fifa_completed.ipynb)

![PCA projection of three player profiles](profiles.png)

## Results

| Question | Finding |
| --- | --- |
| Which nationalities are most represented? | England (1,667), Germany (1,216) and Spain (1,035) lead the dataset. |
| When do ratings level off? | Average ratings stay around 69–70 from ages 27 to 35. A single edition cannot track individual development. |
| Which attackers earn more? | Right wingers have the highest mean wage. Excluding zero entries, strikers and both winger groups share a €4,000 median. |

## Model choice

I compared K-Means, Ward clustering, Gaussian mixtures and DBSCAN on the same 4,000 players. Three-group K-Means scored 0.206 on silhouette. Two groups scored higher at 0.225, but three separated a useful passing profile.

The final model grouped 5,154 attackers, 5,183 defenders and 5,905 playmakers. These broad profiles overlap. For example, the model grouped Messi and Van Dijk together. The notebook also uses nearest neighbours to compare individual players across all 29 skills.

## Run locally

1. Download the [project dataset](https://d3ilbtxij3aepc.cloudfront.net/projects/CDS-Capstone-Projects/PRCP-1004-Fifa20.zip) and extract players_20.csv beside the notebook. The CSV is excluded from this repository.
2. From the repository folder, run the commands below in a Python 3.11 or 3.12 environment.
3. Select the Python 3 kernel and run all cells in order.

~~~bash
python -m pip install -r requirements.txt
python -m jupyter lab fifa_completed.ipynb
~~~

Data source · DataMites PRCP-1004 FIFA 20 project dataset
