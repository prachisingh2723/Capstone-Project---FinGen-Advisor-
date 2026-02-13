📈 FinGen Advisor
A simple Python-based Investment Advisor CLI tool that helps users plan their investments, get personalized advice, compare options, and visualize growth & risk factors.

🚀 Features
- User Management
- Add new users with investment details
- Search existing users from a JSON database
- Personalized Advice
- Suggestions based on investment goals (short-term, medium-term, long-term)
- Comparison Table
- Displays expected returns and risk levels for different investment options
- Visualizations
- 📊 Growth Graph: Shows projected investment growth over time
- ⚠️ Risk Chart: Compares risk levels of different investment options
- Persistent Storage
- User data stored in users.json for easy retrieval

🛠️ Tech Stack
- Python
- Matplotlib – for charts & graphs
- Pandas – for comparison tables
- JSON – for user data storage

📂 Project Structure
investment_advisor/
│── users.json          # Stores user data
│── advisor.py          # Main program file
│── README.md           # Project documentation



▶️ How to Run
- Clone the repository:
git clone https://github.com/your-username/investment-advisor.git
cd investment-advisor
- Install dependencies:
pip install matplotlib pandas
- Run the program:
python advisor.py



📋 Menu Options
- 1. Add New User → Enter investment details and get advice + charts
- 2. Search User → Retrieve stored user info and analysis
- 3. Exit → Quit the program

📊 Example Output
Investment Options Comparison
|  |  |  | 
|  |  |  | 
|  |  |  | 
|  |  |  | 
|  |  |  | 


Growth Graph
- Bar chart showing final investment value for SIP, Stocks, Gold, and FD
Risk Chart
- Bar chart comparing Low, Medium, High risk levels

✅ Future Improvements
- Add more investment options
- Support for inflation-adjusted returns
- Export reports as PDF/Excel
- Web-based UI
