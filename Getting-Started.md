## Prerequisites
- [Git](https://git-scm.com/install/)
- [Node.js 18.x or higher](https://nodejs.org/en/download)
- [Python 3.x or higher](https://www.python.org/downloads/) 
- npm (comes with Node.js download)
- [pip](https://pypi.org/project/pip/)

> [!NOTE]
> Move your `.env` file into the root directory before starting setup.

---

## Development Setup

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

4. **Install dependencies**:

   ```bash
   # From the root directory (frontend dependencies)
   npm install
   ```

   ```bash
   # Navigate to the api folder (backend dependencies)
   cd api
   pip install -r requirements.txt
   ```

   > [!NOTE]
   > If you update any package or dependency, run:
   > ```bash
   > pip freeze > requirements.txt
   > ```
   > Then commit and push the updated `requirements.txt` file to the repository.

5. **Set up environment variables**:
   Create a `.env` file in the root directory.

   > [!NOTE]
   > Get the required environment variable values by contacting one of the team members.

6. **Run the development server**:

   ```bash
   # For Windows Development Environment
   npm run start-all
   ```

   ```bash
   # For Mac Development Environment
   npm run start-all-mac
   ```

7. Open [http://localhost:3000](http://localhost:3000) in your browser.