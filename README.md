## EX4 Implementation of Cluster and Visitor Segmentation for Navigation patterns
### NAME: Shreyas Raj R
### REG NO: 212225220095
### DATE: 

### AIM: 
To implement Cluster and Visitor Segmentation for Navigation patterns in Python.
### Description:
<div align= "justify">Cluster visitor segmentation refers to the process of grouping or categorizing visitors to a website, 
  application, or physical location into distinct clusters or segments based on various characteristics or behaviors they exhibit. 
  This segmentation allows businesses or organizations to better understand their audience and tailor their strategies, marketing efforts, 
  or services to meet the specific needs and preferences of each cluster.</div>
  
### Procedure:
1) Read the CSV file: Use pd.read_csv to load the CSV file into a pandas DataFrame.
2) Define Age Groups by creating a dictionary containing age group conditions using Boolean conditions.
3) Segment Visitors by iterating through the dictionary and filter the visitors into respective age groups.
4) Visualize the result using matplotlib.

### Program:
```python
import pandas as pd
import matplotlib.pyplot as plt

# Read CSV file
df = pd.read_csv("clustervisitor.csv")

# Select Age feature
X = df["Age"].tolist()

# Number of clusters
k = 3

# Step 1: Choose initial centroids (first k values)
centroids = X[:k]

while True:
    clusters = [[] for _ in range(k)]
    labels = []

    # Step 2: Assign each data point to the nearest centroid
    for value in X:
        distances = [abs(value - c) for c in centroids]
        cluster = distances.index(min(distances))
        clusters[cluster].append(value)
        labels.append(cluster)

    # Step 3: Calculate new centroids
    new_centroids = []
    for cluster in clusters:
        if len(cluster) > 0:
            new_centroids.append(sum(cluster) / len(cluster))
        else:
            new_centroids.append(0)

    # Step 4: Stop if centroids do not change
    if new_centroids == centroids:
        break

    centroids = new_centroids

# Add cluster labels to DataFrame
df["Cluster"] = labels

# Display complete dataset
print("Complete Dataset")
print(df)

print("\nVisitor Segmentation (Cluster-wise)\n")

# Display cluster-wise output
for i in range(k):
    print(f"Cluster {i}")
    print(df[df["Cluster"] == i])
    print("-" * 50)

```
### Output:
<img width="596" height="505" alt="image" src="https://github.com/user-attachments/assets/72106dab-df26-4864-ac98-57beaa0f7d18" />
<img width="515" height="257" alt="image-4" src="https://github.com/user-attachments/assets/e1622c87-cc77-4e75-b584-1740ca81ba35" />
<img width="505" height="292" alt="image-3" src="https://github.com/user-attachments/assets/0b3f8437-092c-4211-9a97-28c2caf1aa61" />
<img width="522" height="311" alt="image-2" src="https://github.com/user-attachments/assets/5bbcb002-03ae-4902-a0df-d897ff7632f8" />
<img width="556" height="510" alt="image-1" src="https://github.com/user-attachments/assets/ff34ffc6-c7e6-4471-a696-a18920ccb270" />



### Visualization:
```python

plt.figure(figsize=(8,6))	

colors = ["red", "blue", "green"]

for i in range(k):
    cluster_data = df[df["Cluster"] == i]
    plt.scatter(cluster_data["Age"],
                cluster_data["Cluster"],
                color=colors[i],
                s=80,
                label=f"Cluster {i}")

plt.xlabel("Age")
plt.ylabel("Cluster")
plt.title("Visitor Segmentation using K-Means")
plt.legend()
plt.grid(True)
plt.show()
```
### Output:
<img width="687" height="535" alt="image-5" src="https://github.com/user-attachments/assets/362f9c2d-fc91-4771-8f29-798d50908525" />


### Result:
Thus the Cluster and Visitor Segmentation for Navigation patterns using Python was implemented successfully.
