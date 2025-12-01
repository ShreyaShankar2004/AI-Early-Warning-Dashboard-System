# AI based Early Warning Dashboard

I began with the Login Page, which includes basic validation such as enforcing a minimum 
six-digit password. Once authenticated, users are redirected to the Home Page, which serves 
as the central access point for all system modules. 

Dashboard section is divided into three main sub-views: 

1. Live News – This view showcases eight carefully selected news articles that have the 
potential to impact national or global stability. I have used the News API of 
NewsData.io to fetch this content. Due to API restrictions, I are currently displaying 
only 8 articles at a time. These news items are refreshed every 60 seconds to ensure 
real-time awareness.

2. AI Analysis Summary – This section provides a concise, one-line overview of each 
article. Additionally, it includes interactive visualizations such as country-wise article 
distribution and a ratio of alert vs non-alert news. These charts are dynamic and 
respond directly to the data fetched in the Live News section.

3. Recent Alerts Panel – This panel uses key-word filtering and displays critical news 
using specific keywords such as war, threat, violence, and more. It utilizes the Gemini 
API to identify and surface relevant alerts in real-time.

Moving on to the Data Collection section. Here, users can input URLs, and upon clicking the 
“Analyze” button, the system generates a detailed AI-powered summary of the content. Users 
can add multiple resources; however, they must all be valid URLs. We have developed a 
Retrieval-Augmented Generation (RAG) model to enhance this feature, and it is currently 
trained on a single URL due to OpenAI API constraints. 

The Summary Report compiles all analytical insights into one cohesive view by displaying 
Summary, Key Highlights, Sentiment Analysis, Impact & Implications, Authenticity Score 
and Recommendations which helps user to make informed decisions quickly. 

In the Alerts and Reports section, I are currently using dummy data for demonstration 
purposes. This section allows filtering based on various parameters such as risk level — high, 
medium, or low — as well as filters for country, state, and date. 

Next is the User Management module. This is built on a role-based access control model. 

As an admin, I have the ability to add new users, modify their roles, and delete existing users. 
There are two additional roles: 

• The Viewer, who can only view the data and has no editing rights, 

• And the Editor, who has permissions to edit roles but not manage users. 

The System Settings section includes configuration options that are currently developed on 
the frontend and will be integrated with backend functionality in future iterations. 

Finally, the Profile Page displays user details. Any edits made here are immediately reflected 
on the frontend. 

