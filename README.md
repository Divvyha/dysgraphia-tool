\# A Smart System for Early Screening and Support of Dysgraphia Using Deep Learning



A Deep Learning-based Dysgraphia Screening and Assistive Learning System designed to identify handwriting difficulties in children and provide interactive exercises for handwriting improvement.



This project combines handwriting analysis, hybrid deep learning models, and assistive educational activities to support early dysgraphia screening and intervention.



\# Project Overview



Dysgraphia is a neurological learning disorder that affects handwriting ability, spacing, alignment, and writing consistency.



This project provides an automated screening system using handwriting image analysis and deep learning techniques.



The system:

\- Detects dysgraphia from handwriting samples

\- Uses deep learning models for classification

\- Provides assistive handwriting activities

\- Supports continuous learning and improvement



\# Key Features



\## Dysgraphia Screening

\- Handwriting image upload

\- Automatic handwriting analysis

\- Dysgraphic / Non-Dysgraphic prediction

\- Real-time feedback



\## Assistive Learning Activities

\- Trace the Path

\- Build the Word

\- Build a Sentence

\- Dot-to-Dot Tracing

\- Fill Missing Letters

\- Warm-up Activities



\# Technologies Used



\## Frontend

\- React.js

\- HTML

\- CSS

\- JavaScript



\## Backend

\- Python

\- Flask

\- Flask-CORS



\## Machine Learning

\- NumPy

\- Pandas

\- OpenCV

\- Scikit-learn



\# Deep Learning Models



\## CNN + LSTM

\- Accuracy: 92.31%



\## DTGM-GCN + LSTM

\- Accuracy: 84.24%



\# Project Structure



```bash

dysgraphia-tool/

│

├── backend/

├── frontend/

├── screenshots/

├── graph.py

├── .gitignore

└── README.md

```



\# How to Run the Project



\## Backend Setup



```bash

cd backend

python server.py

```



Backend runs at:



```bash

http://127.0.0.1:5000

```



\## Frontend Setup



```bash

cd frontend

npm install

npm start

```



Frontend runs at:



```bash

http://localhost:3000

```



\# Screenshots



\## Dysgraphia Screening



!\[Dysgraphia Screening](screenshots/Dysgraphia%20Screening.png)



\## Non-Dysgraphia Detection



!\[Non Dysgraphia](screenshots/Non%20-%20Dysgraphia.png)



\## Trace the Path Activity



!\[Trace the Path](screenshots/Trace%20the%20path.png)



\## Build a Sentence Activity



!\[Build a Sentence](screenshots/Build%20a%20Sentence.png)



\## Build the Word Activity



!\[Build the Word](screenshots/Build%20the%20word.png)



\## Dot-to-Dot Activity



!\[Dot-to-Dot](screenshots/Dot-to-Dot.png)



\## Fill the Missing Letters Activity



!\[Fill Missing Letters](screenshots/Fill%20the%20Missing%20Letters.png)



\## Warm Up Videos



!\[Warm Up Videos](screenshots/Warm%20Up%20Videos.png)



\# Results



\## CNN + LSTM

\- Accuracy: 92.31%

\- Precision: 0.97

\- Recall: 0.96

\- F1-Score: 0.95



\## DTGM-GCN + LSTM

\- Accuracy: 84.24%

\- Precision: 0.82

\- Recall: 0.84

\- F1-Score: 0.87



\# Future Enhancements



\- Cloud deployment

\- Mobile application support

\- Real-time handwriting capture

\- Multi-language handwriting analysis



