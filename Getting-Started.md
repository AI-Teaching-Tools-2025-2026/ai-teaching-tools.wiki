## Getting Started
### Prerequisites
- [Git](https://git-scm.com/install/)
- [Node.js 18.x or higher](https://nodejs.org/en/download)
- [Python 3.x or higher](https://www.python.org/downloads/) 
- npm (comes with Node.js download)
- [pip](https://pypi.org/project/pip/)

### Develoment Setup
1. **Clone the repository** from GitHub
   ```bash
   git clone https://github.com/ai-teaching-tools.git
   cd ai-teaching-tools
   ```
2. **Add upstream remote**:
   ```bash
   git remote add upstream https://github.com/AI-Teaching-Tools-2025-2026/ai-teaching-tools.git
   ```
3. **If any changes are made to the code**:
   ```bash
   # Check for differences between your local instance and the remote instance
   git status
   ```
   ```bash
   # If there are any differences
   git pull origin main
   ```
   
4. Install dependencies:
   ```bash
   # For frontend, from the root directory
   npm install
   ```
   ```bash
   # For backend, from the backend directory
   pip install -r requirements.txt
   ```
   > [!NOTE]
   > If you update any package or dependency, run `pip freeze > requirements.txt` to capture the updated versions, then commit and push the changes to the repository.
5. Set up environment variables (create a `.env.local` file):
   > [!NOTE] 
   > Get this information by contacting one of the team members. 

6. Run the development server (requires two terminal instances):
   ```bash
   # For frontend, from the root directory
   npm run dev
   ```
   ```bash
   # For Backend, from the backend directory
   python -m uvicorn main:app --reload
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser