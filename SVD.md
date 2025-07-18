<img width="1960" height="880" alt="image" src="https://github.com/user-attachments/assets/e44d75d7-7dbc-4f0d-9045-5b18a79e8109" />
<img width="2014" height="902" alt="image" src="https://github.com/user-attachments/assets/4737efd5-59fc-43aa-9cab-f8bc5233b5c0" />
<img width="2006" height="564" alt="image" src="https://github.com/user-attachments/assets/b7dfd472-28c5-4c7e-ac58-75df7dc9846b" />
<img width="1980" height="954" alt="image" src="https://github.com/user-attachments/assets/0dcab763-f848-4b9f-a44c-4282cf49362d" />
<img width="1950" height="768" alt="image" src="https://github.com/user-attachments/assets/f2e507dc-d685-46c8-89db-a272ada58f54" />
<img width="2030" height="228" alt="image" src="https://github.com/user-attachments/assets/fa417f84-70d7-466f-a506-24817968ce7b" />
<img width="1998" height="890" alt="image" src="https://github.com/user-attachments/assets/b0099f83-0078-4f13-ad41-bda2f4af037e" />
<img width="2112" height="812" alt="image" src="https://github.com/user-attachments/assets/ae656785-b8cc-400b-9b2e-f9f5ac673430" />
In Python:

```python
import numpy as np

A = np.array([[1, 2], [3, 4], [5, 6]])
U, S, Vt = np.linalg.svd(A, full_matrices=False)
Sigma = np.diag(S)
reconstructed = np.dot(U, np.dot(Sigma, Vt))
print(reconstructed)  # Outputs original A
```

<img width="2032" height="772" alt="image" src="https://github.com/user-attachments/assets/968ff8e0-9230-4472-9cf9-f9a874486505" />
<img width="1904" height="510" alt="image" src="https://github.com/user-attachments/assets/568236e9-ad2c-4b7c-b33f-61a058f2b822" />

<img width="2024" height="802" alt="image" src="https://github.com/user-attachments/assets/5e9789b4-511e-46b4-9365-2d6df3ae8115" />

<img width="1866" height="748" alt="image" src="https://github.com/user-attachments/assets/2cbf48ef-aa33-4015-a6ed-6c5a5fce3751" />
<img width="1962" height="342" alt="image" src="https://github.com/user-attachments/assets/155d4ca5-46b3-4977-8609-a26315a7e9a6" />

<img width="1988" height="658" alt="image" src="https://github.com/user-attachments/assets/2084f4df-541e-4924-9930-5b7611f824a0" />
<img width="1968" height="274" alt="image" src="https://github.com/user-attachments/assets/ac3a1a2d-b7f3-47f0-acf4-42aa915f740b" />


```python
import numpy as np

# Create synthetic dataset
users = ['User1', 'User2', 'User3', 'User4', 'User5']
movies = ['Action1', 'Comedy1', 'Drama1', 'SciFi1']

# Synthetic ratings matrix (5 users x 4 movies)
# Rows: users, Columns: movies
ratings = np.array([
    [5, 4, 1, 2],  # User1 likes action and comedy
    [4, 5, 2, 1],  # User2 likes action and comedy
    [1, 2, 5, 4],  # User3 likes drama and scifi
    [2, 1, 4, 5],  # User4 likes drama and scifi
    [3, 3, 3, 3]   # User5 average
])

print("Ratings Matrix:")
print(ratings)

# Apply SVD
U, S, Vt = np.linalg.svd(ratings, full_matrices=False)

print("\nU (Left singular vectors):")
print(U)
print("\nS (Singular values):")
print(S)
print("\nVt (Right singular vectors transpose):")
print(Vt)

# Reconstruct the matrix
reconstructed = np.dot(U, np.dot(np.diag(S), Vt))
print("\nReconstructed Matrix:")
print(np.round(reconstructed, decimals=1))
```

<img width="2012" height="930" alt="image" src="https://github.com/user-attachments/assets/e1e404e6-7810-4dcc-b25e-24702a33806a" />

<img width="1944" height="482" alt="image" src="https://github.com/user-attachments/assets/31a1c3a0-e8df-43ce-ac21-11e7927269d8" />


```text
Ratings Matrix:
[[5 4 1 2]
 [4 5 2 1]
 [1 2 5 4]
 [2 1 4 5]
 [3 3 3 3]]

U (Left singular vectors):
[[-4.47213595e-01  5.00000000e-01 -5.00000000e-01  2.48152433e-01]
 [-4.47213595e-01  5.00000000e-01  5.00000000e-01  1.98509768e-01]
 [-4.47213595e-01 -5.00000000e-01  5.00000000e-01  2.48152433e-01]
 [-4.47213595e-01 -5.00000000e-01 -5.00000000e-01  1.98509768e-01]
 [-4.47213595e-01 -1.11022302e-16  2.22044605e-16 -8.93324401e-01]]

S (Singular values):
[1.34164079e+01 6.00000000e+00 2.00000000e+00 3.80361933e-16]

Vt (Right singular vectors transpose):
[[-0.5 -0.5 -0.5 -0.5]
 [ 0.5  0.5 -0.5 -0.5]
 [-0.5  0.5  0.5 -0.5]
 [ 0.5 -0.5  0.5 -0.5]]

Reconstructed Matrix:
[[5. 4. 1. 2.]
 [4. 5. 2. 1.]
 [1. 2. 5. 4.]
 [2. 1. 4. 5.]
 [3. 3. 3. 3.]]
```

<img width="1962" height="382" alt="image" src="https://github.com/user-attachments/assets/99c5de43-737d-41d2-b6ff-d245536b8e5a" />

<img width="1930" height="662" alt="image" src="https://github.com/user-attachments/assets/19edd27a-8c72-49fb-8e3f-ab1a6d451c22" />

<img width="1934" height="978" alt="image" src="https://github.com/user-attachments/assets/a0b5226d-1bce-4845-9c10-d546f8a25863" />


```text
[[-0.447  0.500 -0.500  0.248]
 [-0.447  0.500  0.500  0.198]
 [-0.447 -0.500  0.500  0.248]
 [-0.447 -0.500 -0.500  0.198]
 [-0.447  0.000  0.000 -0.893]]
```

<img width="1914" height="788" alt="image" src="https://github.com/user-attachments/assets/072685a7-cb58-456a-9918-ce820f5ec737" />
<img width="2012" height="628" alt="image" src="https://github.com/user-attachments/assets/1a2c087c-8dcc-4286-9f07-16e2b5fd368d" />
<img width="1974" height="660" alt="image" src="https://github.com/user-attachments/assets/a352528f-e15f-4c91-9c7a-84e0f08fec79" />
<img width="2004" height="840" alt="image" src="https://github.com/user-attachments/assets/826e661a-2dfa-4baf-9cda-3b0996509f33" />
<img width="1012" height="274" alt="image" src="https://github.com/user-attachments/assets/e3b2a3b0-b7f0-450a-9c08-48c15d3bb731" />

```text
[[-6.0  3.0 -1.0  0.0]
 [-6.0  3.0  1.0  0.0]
 [-6.0 -3.0  1.0  0.0]
 [-6.0 -3.0 -1.0  0.0]
 [-6.0  0.0  0.0  0.0]]
```
<img width="2026" height="748" alt="image" src="https://github.com/user-attachments/assets/85c0e2fd-5ad6-4e96-80bf-6093fd8fbaef" />

---

<img width="2002" height="632" alt="image" src="https://github.com/user-attachments/assets/d11eb3fc-da4f-434b-8f50-31792bc2488d" />

<img width="1954" height="512" alt="image" src="https://github.com/user-attachments/assets/f88b02b2-3245-435e-925f-fb5a0940649b" />

<img width="2124" height="700" alt="image" src="https://github.com/user-attachments/assets/d2b63f46-0f7d-4092-aa24-e49cde5427bd" />
<img width="1984" height="210" alt="image" src="https://github.com/user-attachments/assets/3aa20020-1e12-46a0-a376-63b431439319" />


---

<img width="2124" height="618" alt="image" src="https://github.com/user-attachments/assets/c84e52a6-faa0-40c1-ad8f-50041e4228ed" />
<img width="2010" height="760" alt="image" src="https://github.com/user-attachments/assets/eea1c152-0da7-49a8-85ed-8cfe1c76973b" />
<img width="2002" height="612" alt="image" src="https://github.com/user-attachments/assets/3991e018-9704-4d2e-b1b5-c1d68b3bb035" />
<img width="1996" height="808" alt="image" src="https://github.com/user-attachments/assets/f3dbeb8c-6c68-43b4-abf8-dff03f04ad08" />

<img width="1920" height="876" alt="image" src="https://github.com/user-attachments/assets/1dd75404-b94d-440c-aa55-5eaa0d8848af" />

<img width="1146" height="102" alt="image" src="https://github.com/user-attachments/assets/121b4c3d-9d24-426e-97a7-59562731de1f" />


```python
import numpy as np
from sklearn.decomposition import TruncatedSVD

# Toy ratings matrix (centered for PCA-like)
ratings = np.array([[5,4,1,2],[4,5,2,1],[1,2,5,4],[2,1,4,5],[3,3,3,3]])
centered = ratings - np.mean(ratings, axis=0)

svd = TruncatedSVD(n_components=2)  # Reduce to 2 dims
scores = svd.fit_transform(centered)  # This computes approx. U_k Σ_k

print("PC Scores:\n", np.round(scores, 2))
```

Output (approximate):

```text
[[ 3.0  1.0]
 [ 3.0 -1.0]
 [-3.0  1.0]
 [-3.0 -1.0]
 [ 0.0  0.0]]
```

<img width="1948" height="352" alt="image" src="https://github.com/user-attachments/assets/335b8b95-26e0-40e4-aefb-cc98cebd6fe8" />

---

<img width="1946" height="778" alt="image" src="https://github.com/user-attachments/assets/f2ba41a0-0c2a-431e-852d-8309e658a48e" />
<img width="1594" height="504" alt="image" src="https://github.com/user-attachments/assets/13f023c0-7710-4b68-a368-8ecec7ccac96" />

<img width="1972" height="542" alt="image" src="https://github.com/user-attachments/assets/11811a6c-df28-47fa-b4a6-8ff589e42739" />

<img width="1922" height="906" alt="image" src="https://github.com/user-attachments/assets/dccc4d82-2f8c-4ae6-8e46-dec9749321ea" />

<img width="1524" height="228" alt="image" src="https://github.com/user-attachments/assets/3823ca47-4cae-4e83-8032-54f024fb8678" />

```python
import numpy as np

# Centered ratings (mean-subtracted per column)
centered = np.array([[ 2.,  1., -2., -1.],
                     [ 1.,  2., -1., -2.],
                     [-2., -1.,  2.,  1.],
                     [-1., -2.,  1.,  2.],
                     [ 0.,  0.,  0.,  0.]])

U, S, Vt = np.linalg.svd(centered, full_matrices=False)

print("Right singular vectors (V^T rows):")
print(np.round(Vt, 2))
print("\nSingular values (importance):", np.round(S, 2))
print("\nU @ diag(S) [scores]:")
print(np.round(np.dot(U, np.diag(S)), 2))
```


<img width="1576" height="316" alt="image" src="https://github.com/user-attachments/assets/369e5f78-063e-4581-9857-39654315a9e1" />

---

<img width="2006" height="848" alt="image" src="https://github.com/user-attachments/assets/4f829b03-0e7d-4147-9102-44083f9e0b79" />

<img width="2016" height="988" alt="image" src="https://github.com/user-attachments/assets/2a62a904-b84e-4f7e-b5c4-7c6f4b109e41" />

<img width="2054" height="788" alt="image" src="https://github.com/user-attachments/assets/73ed59cf-5040-4aef-9516-1c5d4c3c964f" />

---

<img width="2006" height="944" alt="image" src="https://github.com/user-attachments/assets/e7e74d8b-bace-4b4f-af3c-6eea7bb15b89" />
<img width="1994" height="420" alt="image" src="https://github.com/user-attachments/assets/e142c271-90d9-4b86-b963-b5d3f61fc19d" />

---

<img width="1952" height="886" alt="image" src="https://github.com/user-attachments/assets/44ef8c9e-6623-4b9e-bd57-843346a2dff9" />

<img width="1864" height="472" alt="image" src="https://github.com/user-attachments/assets/d35a1820-97a0-4e4c-b3f7-07afda252e91" />

<img width="1982" height="354" alt="image" src="https://github.com/user-attachments/assets/636c6c51-18c9-43a8-a1f6-260070f16867" />

<img width="1998" height="724" alt="image" src="https://github.com/user-attachments/assets/850a0308-c748-494d-934a-ceff59b6ff56" />

<img width="1896" height="736" alt="image" src="https://github.com/user-attachments/assets/704ea15d-7f95-4f45-883d-ab748e233b23" />

<img width="2030" height="984" alt="image" src="https://github.com/user-attachments/assets/8feff514-7d8f-450d-a43d-f528fb4f707d" />
