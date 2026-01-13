# Product Manager Challenge: AI-Powered Supplier Intelligence Dashboard

## 🎯 Challenge Overview

Build an **AI-powered Supplier Intelligence Dashboard** that demonstrates your ability to translate complex procurement challenges into clear, user-centric product solutions. This challenge combines strategic product thinking with hands-on technical implementation using modern SaaS technologies.

**Time Estimate:** 3-5 hours  
**Tech Stack:** SvelteKit, TypeScript, Tailwind CSS

---

## 📋 Business Context

You're a Product Manager at a B2B procurement platform. The Customer Success team reports that procurement professionals struggle with:

1. **Supplier Risk Assessment** - Manual evaluation of supplier reliability takes 2-3 days per vendor
2. **Data Fragmentation** - Supplier information scattered across emails, spreadsheets, and ERP systems  
3. **Reactive Decision Making** - No proactive alerts for supplier performance issues or opportunities

Your mission: Design and prototype a **Supplier Intelligence Dashboard** that aggregates supplier data, surfaces actionable insights, and reduces time-to-decision from days to minutes.

---

## 🎨 Product Requirements

### Part 1: Product Strategy & Discovery (Written Deliverable)

Create a brief product specification document (`PRODUCT_SPEC.md`) that includes:

1. **User Personas** (2-3 key users)
   - Who will use this feature?
   - What are their pain points and goals?

2. **Problem Statement**
   - Articulate the core problem in 2-3 sentences
   - What is the business impact of solving this?

3. **User Stories & Acceptance Criteria**
   - Write 3-5 user stories following the format: "As a [persona], I want [action] so that [benefit]"
   - Define clear acceptance criteria for each story

4. **Success Metrics**
   - Define 3-5 KPIs to measure feature success
   - How would you track adoption and impact?

5. **Competitive Analysis**
   - Brief overview of how 2-3 existing procurement/SRM tools handle supplier intelligence

6. **Roadmap & Prioritization**
   - Using MoSCoW (Must have, Should have, Could have, Won't have), prioritize features
   - Explain your rationale

---

### Part 2: Technical Implementation (Code Deliverable)

Build a **functional prototype** using **SvelteKit + TypeScript + Tailwind CSS**.

#### Core Features (Must Have):

1. **Supplier Dashboard Overview**
   - Display list of suppliers with key metrics (performance score, risk level, spend volume)
   - Color-coded risk indicators (Green/Yellow/Red)
   - Search & filter functionality

2. **Supplier Detail View**
   - Detailed supplier profile page
   - Performance metrics visualization (charts/graphs)
   - Recent activity timeline
   - Risk factors breakdown

3. **AI-Powered Insights Panel**
   - Simulate AI-generated insights (you can hardcode smart recommendations)
   - Examples:
     - "Supplier X delivery performance dropped 15% this quarter - consider alternative sourcing"
     - "Supplier Y shows strong ESG compliance - opportunity for preferred vendor status"
   - Actionable recommendations with "Take Action" CTAs

4. **Data Visualization**
   - At least 2 chart types (line chart for trends, bar chart for comparisons, etc.)
   - Use a charting library (Chart.js, D3.js, or similar)

5. **Responsive Design**
   - Mobile-friendly layout
   - Clean, professional UI using Tailwind CSS

#### Nice to Have (Bonus Points):

- **Real-time Mock Updates** - Simulate live data updates using WebSockets or intervals
- **Export Functionality** - Download supplier report as CSV/PDF
- **Comparison Mode** - Side-by-side supplier comparison
- **Advanced Filters** - Multi-criteria filtering (risk level, category, geography)
- **Dark Mode** - Toggle between light/dark themes

---

## 🗂️ Mock Data Structure

Use this sample data structure (feel free to expand):

```typescript
interface Supplier {
  id: string;
  name: string;
  category: string; // e.g., "Raw Materials", "Logistics", "IT Services"
  riskScore: number; // 0-100 (0 = high risk, 100 = low risk)
  performanceScore: number; // 0-100
  annualSpend: number; // in USD
  location: string;
  lastAuditDate: string;
  complianceStatus: "compliant" | "at-risk" | "non-compliant";
  recentActivity: Activity[];
}

interface Activity {
  date: string;
  type: "order" | "payment" | "audit" | "issue";
  description: string;
}

interface AIInsight {
  id: string;
  supplierId: string;
  severity: "info" | "warning" | "critical";
  category: "performance" | "risk" | "opportunity" | "compliance";
  message: string;
  recommendation: string;
  generatedAt: string;
}
```

**Create mock data for at least 10 suppliers** with diverse risk profiles and performance patterns.

---

## 🛠️ Technical Setup

### Prerequisites
- Node.js 18+ installed
- npm or pnpm package manager

### Getting Started

```bash
# Create SvelteKit project
npm create svelte@latest supplier-intelligence-dashboard
cd supplier-intelligence-dashboard

# Install dependencies
npm install
npm install -D tailwindcss postcss autoprefixer
npm install chart.js

# Setup Tailwind CSS
npx tailwindcss init -p

# Run dev server
npm run dev
```

### Project Structure

```
src/
├── routes/
│   ├── +page.svelte          # Dashboard overview
│   └── suppliers/
│       └── [id]/
│           └── +page.svelte  # Supplier detail page
├── lib/
│   ├── components/
│   │   ├── SupplierCard.svelte
│   │   ├── RiskBadge.svelte
│   │   ├── InsightsPanel.svelte
│   │   └── PerformanceChart.svelte
│   ├── data/
│   │   └── mockSuppliers.ts   # Mock data
│   └── utils/
│       └── calculations.ts    # Helper functions
└── app.css                    # Tailwind imports
```

---

## 📊 Evaluation Criteria

Your submission will be evaluated on:

### Product Thinking (40%)
- **User-Centricity:** Clear understanding of user needs and pain points
- **Strategic Prioritization:** Logical feature prioritization with clear rationale
- **Data-Driven Approach:** Well-defined success metrics and KPIs
- **Problem-Solving:** Thoughtful solutions to complex procurement challenges
- **Communication:** Clear, concise documentation that could be shared with stakeholders

### Technical Execution (40%)
- **Code Quality:** Clean, readable TypeScript code with proper types
- **Architecture:** Well-organized component structure and data flow
- **UI/UX Design:** Intuitive, professional interface using Tailwind
- **Functionality:** Working features that meet requirements
- **Performance:** Efficient rendering and smooth interactions

### Innovation & Polish (20%)
- **AI/ML Understanding:** Realistic AI insight simulation
- **Attention to Detail:** Polish, error handling, edge cases
- **Bonus Features:** Going beyond requirements
- **Documentation:** Clear README with setup instructions

---

## 📦 Submission Guidelines

1. **Fork this repository** or create a new public GitHub repo
2. **Commit regularly** with clear, descriptive messages
3. **Include the following files:**
   - `PRODUCT_SPEC.md` - Your product strategy document
   - `README.md` - Setup instructions and feature overview
   - Complete SvelteKit application code
   - Screenshots or GIF demo of the working app
4. **Deploy your app** (optional but impressive):
   - Vercel: `npm run build && vercel deploy`
   - Netlify: Connect GitHub repo
5. **Share the repo link** with your recruiter/hiring manager

---

## 💡 Tips for Success

✅ **Think like a PM:** Start with user research insights, not features  
✅ **Show your work:** Document decisions and trade-offs  
✅ **Focus on value:** Prioritize features that deliver maximum user impact  
✅ **Balance speed & quality:** MVP is better than perfect but incomplete  
✅ **Use AI wisely:** Leverage ChatGPT/Claude for boilerplate, but demonstrate original thinking  
✅ **Test the UX:** Put yourself in the procurement professional's shoes  
✅ **Storytelling matters:** Explain *why* you made each decision

---

## 🎓 Resources

- [SvelteKit Docs](https://kit.svelte.dev/docs)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [Chart.js](https://www.chartjs.org/docs/latest/)
- [Procurement Best Practices](https://www.cips.org/) - Chartered Institute of Procurement & Supply
- [Supplier Risk Management Guide](https://www.gartner.com/en/supply-chain/topics/supplier-risk-management)

---

## ❓ FAQ

**Q: Can I use a different tech stack?**  
A: SvelteKit + TypeScript is preferred to match the company stack, but React/Next.js is acceptable if you explain why.

**Q: How much time should I spend?**  
A: Aim for 3-5 hours. Quality > quantity. We value thoughtful product decisions over feature bloat.

**Q: Can I use AI coding assistants?**  
A: Yes! Modern PMs work with AI tools. Show us how you leverage them effectively.

**Q: What if I'm not a developer?**  
A: Focus on the product spec (Part 1) and create high-fidelity wireframes/prototypes in Figma instead of code.

**Q: Should the AI insights be real?**  
A: No need for real ML models. Hardcoded smart recommendations with realistic logic are perfectly fine.

---

## 🚀 Ready to Start?

1. Fork this repo
2. Read the requirements carefully
3. Start with Part 1 (Product Spec)
4. Build your prototype (Part 2)
5. Polish, document, and submit!

**Good luck! We're excited to see your product thinking in action.** 🎉

---

*This challenge is designed to simulate real product manager work - translating business problems into user-centric solutions, collaborating with engineering through clear specs, and shipping value iteratively.*
