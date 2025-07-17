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
