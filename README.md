# 1. Clone the repository
git clone https://github.com/your-org/autistic-friendly-parenting-coach.git
cd autistic-friendly-parenting-coach

# 2. Install frontend & backend dependencies
pnpm install

# 3. Set up the AI/ML service
cd services/ai-engine
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cd ../..

# 4. Copy environment config
cp .env.example .env