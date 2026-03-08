Welcome to the Levo-Az-Tools wiki!
`import { useState, useEffect, useRef } from "react";

const PLANS = [
  {
    name: "Foundation",
    price: "$997",
    tag: null,
    features: [
      "Step By Step Video & Written Curriculum",
      "Lifetime Access to Materials",
      "Work Templates & Guides",
      "Free Complete A-Z e-Book Guide (PDF)",
    ],
  },
  {
    name: "Growth",
    price: "$1,997",
    tag: "Best Value",
    features: [
      "Everything in Foundation, plus:",
      "Group Virtual Assistance from Amazon Expert",
      "Unlock Private Resource Vault",
      "Weekly LIVE Q&A with Alana Lambert",
    ],
  },
  {
    name: "Empire",
    price: "$5,497",
    tag: null,
    features: [
      "Everything in Growth, plus:",
      "Free 30 Hour 1-on-1 Strategy Session (DWY)",
      "$250 off Phase 2 of Levo",
      "Advanced PPC Bonus Lessons",
      "Access to Levo AZ AI",
    ],
  },
];

const formatCurrency = (num) => {
  if (isNaN(num) || num === null || num === undefined) return "$0.00";
  return "$" + Number(num).toFixed(2).replace(/\B(?=(\d{3})+(?!\d))/g, ",");
};

const formatPercent = (num) => {
  if (isNaN(num) || num === null || num === undefined) return "0%";
  return Number(num).toFixed(1) + "%";
};

function InputField({ label, prefix, suffix, value, onChange, tooltip }) {
  const [focused, setFocused] = useState(false);
  return (
    <div style={{ marginBottom: 16 }}>
      <label
        style={{
          display: "block",
          fontSize: 13,
          fontFamily: "'Outfit', sans-serif",
          color: "#b8a88a",
          marginBottom: 6,
          letterSpacing: "0.03em",
          fontWeight: 500,
        }}
      >
        {label}
        {tooltip && (
          <span
            title={tooltip}
            style={{
              marginLeft: 6,
              display: "inline-flex",
              alignItems: "center",
              justifyContent: "center",
              width: 16,
              height: 16,
              borderRadius: "50%",
              background: "rgba(184,168,138,0.15)",
              color: "#b8a88a",
              fontSize: 10,
              cursor: "help",
              fontWeight: 700,
            }}
          >
            ?
          </span>
        )}
      </label>
      <div
        style={{
          display: "flex",
          alignItems: "center",
          background: focused ? "rgba(255,255,255,0.07)" : "rgba(255,255,255,0.04)",
          border: focused ? "1px solid #b8a88a" : "1px solid rgba(255,255,255,0.08)",
          borderRadius: 8,
          padding: "0 12px",
          transition: "all 0.2s",
        }}
      >
        {prefix && (
          <span style={{ color: "#b8a88a", fontFamily: "'Outfit', sans-serif", fontSize: 15, marginRight: 4 }}>
            {prefix}
          </span>
        )}
        <input
          type="number"
          value={value}
          onChange={(e) => onChange(e.target.value === "" ? "" : Number(e.target.value))}
          onFocus={() => setFocused(true)}
          onBlur={() => setFocused(false)}
          style={{
            flex: 1,
            background: "transparent",
            border: "none",
            outline: "none",
            color: "#fff",
            fontFamily: "'Outfit', sans-serif",
            fontSize: 15,
            padding: "10px 0",
            width: "100%",
          }}
        />
        {suffix && (
          <span style={{ color: "#b8a88a", fontFamily: "'Outfit', sans-serif", fontSize: 13, marginLeft: 4 }}>
            {suffix}
          </span>
        )}
      </div>
    </div>
  );
}

function ResultCard({ label, value, highlight, sub }) {
  return (
    <div
      style={{
        background: highlight ? "linear-gradient(135deg, rgba(184,168,138,0.15), rgba(184,168,138,0.05))" : "rgba(255,255,255,0.03)",
        border: highlight ? "1px solid rgba(184,168,138,0.3)" : "1px solid rgba(255,255,255,0.06)",
        borderRadius: 12,
        padding: "18px 20px",
        textAlign: "center",
        flex: 1,
        minWidth: 140,
      }}
    >
      <div
        style={{
          fontSize: 12,
          color: "#b8a88a",
          fontFamily: "'Outfit', sans-serif",
          letterSpacing: "0.06em",
          textTransform: "uppercase",
          marginBottom: 6,
          fontWeight: 500,
        }}
      >
        {label}
      </div>
      <div
        style={{
          fontSize: highlight ? 28 : 22,
          fontFamily: "'Playfair Display', serif",
          color: highlight ? "#e8dcc8" : "#fff",
          fontWeight: 700,
          lineHeight: 1.1,
        }}
      >
        {value}
      </div>
      {sub && (
        <div style={{ fontSize: 11, color: "rgba(184,168,138,0.6)", marginTop: 4, fontFamily: "'Outfit', sans-serif" }}>
          {sub}
        </div>
      )}
    </div>
  );
}

function ProfitBar({ label, value, max, color }) {
  const pct = max > 0 ? Math.min(Math.abs(value) / max * 100, 100) : 0;
  return (
    <div style={{ marginBottom: 10 }}>
      <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 4 }}>
        <span style={{ fontSize: 12, color: "#b8a88a", fontFamily: "'Outfit', sans-serif", fontWeight: 500 }}>{label}</span>
        <span style={{ fontSize: 12, color: "#fff", fontFamily: "'Outfit', sans-serif" }}>{formatCurrency(value)}</span>
      </div>
      <div style={{ height: 6, background: "rgba(255,255,255,0.06)", borderRadius: 3, overflow: "hidden" }}>
        <div
          style={{
            width: `${pct}%`,
            height: "100%",
            background: color,
            borderRadius: 3,
            transition: "width 0.5s ease",
          }}
        />
      </div>
    </div>
  );
}

export default function LevoAZProfitCalculator() {
  const [salesPrice, setSalesPrice] = useState(29.99);
  const [unitsSold, setUnitsSold] = useState(100);
  const [cogsPerUnit, setCogsPerUnit] = useState(6.5);
  const [amazonFees, setAmazonFees] = useState(4.5);
  const [shippingCost, setShippingCost] = useState(3.25);
  const [marketingCost, setMarketingCost] = useState(150);
  const [storageFees, setStorageFees] = useState(50);
  const [otherExpenses, setOtherExpenses] = useState(0);
  const [showPlans, setShowPlans] = useState(false);
  const [animateIn, setAnimateIn] = useState(false);
  const plansRef = useRef(null);

  useEffect(() => {
    setTimeout(() => setAnimateIn(true), 100);
  }, []);

  const totalRevenue = (salesPrice || 0) * (unitsSold || 0);
  const totalCOGS = (cogsPerUnit || 0) * (unitsSold || 0);
  const grossProfit = totalRevenue - totalCOGS;
  const totalAmazonFees = (amazonFees || 0) * (unitsSold || 0);
  const totalShipping = (shippingCost || 0) * (unitsSold || 0);
  const totalOpEx = totalAmazonFees + totalShipping + (marketingCost || 0) + (storageFees || 0) + (otherExpenses || 0);
  const netProfit = grossProfit - totalOpEx;
  const profitMargin = totalRevenue > 0 ? (netProfit / totalRevenue) * 100 : 0;
  const profitPerUnit = unitsSold > 0 ? netProfit / unitsSold : 0;
  const roiPercent = totalCOGS > 0 ? (netProfit / totalCOGS) * 100 : 0;

  const scrollToPlans = () => {
    setShowPlans(true);
    setTimeout(() => {
      plansRef.current?.scrollIntoView({ behavior: "smooth", block: "start" });
    }, 100);
  };

  return (
    <div
      style={{
        minHeight: "100vh",
        background: "#0c0b0a",
        color: "#fff",
        fontFamily: "'Outfit', sans-serif",
        position: "relative",
        overflow: "hidden",
      }}
    >
      <link
        href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400&display=swap"
        rel="stylesheet"
      />
      {/* Ambient background */}
      <div
        style={{
          position: "fixed",
          top: 0, left: 0, right: 0, bottom: 0,
          background: "radial-gradient(ellipse at 20% 0%, rgba(184,168,138,0.06) 0%, transparent 60%), radial-gradient(ellipse at 80% 100%, rgba(184,168,138,0.04) 0%, transparent 50%)",
          pointerEvents: "none",
          zIndex: 0,
        }}
      />

      <div style={{ position: "relative", zIndex: 1 }}>
        {/* Nav */}
        <nav
          style={{
            display: "flex",
            alignItems: "center",
            justifyContent: "space-between",
            padding: "20px 32px",
            borderBottom: "1px solid rgba(255,255,255,0.04)",
            maxWidth: 1200,
            margin: "0 auto",
          }}
        >
          <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
            <div
              style={{
                width: 36,
                height: 36,
                background: "linear-gradient(135deg, #b8a88a, #8a7a60)",
                borderRadius: 8,
                display: "flex",
                alignItems: "center",
                justifyContent: "center",
                fontFamily: "'Playfair Display', serif",
                fontWeight: 700,
                fontSize: 16,
                color: "#0c0b0a",
              }}
            >
              L
            </div>
            <span style={{ fontFamily: "'Playfair Display', serif", fontSize: 20, fontWeight: 600, letterSpacing: "0.04em" }}>
              LEVO<span style={{ color: "#b8a88a" }}>AZ</span>
            </span>
          </div>
          <div style={{ display: "flex", gap: 28, fontSize: 13, fontWeight: 500, letterSpacing: "0.04em" }}>
            {["Home", "About", "Blog", "Shop"].map((l) => (
              <a
                key={l}
                href="https://www.levoaz.com"
                target="_blank"
                rel="noopener"
                style={{ color: "rgba(255,255,255,0.5)", textDecoration: "none", transition: "color 0.2s" }}
                onMouseEnter={(e) => (e.target.style.color = "#b8a88a")}
                onMouseLeave={(e) => (e.target.style.color = "rgba(255,255,255,0.5)")}
              >
                {l}
              </a>
            ))}
          </div>
        </nav>

        {/* Hero */}
        <section
          style={{
            textAlign: "center",
            padding: "60px 24px 40px",
            maxWidth: 700,
            margin: "0 auto",
            opacity: animateIn ? 1 : 0,
            transform: animateIn ? "translateY(0)" : "translateY(20px)",
            transition: "all 0.8s cubic-bezier(0.16, 1, 0.3, 1)",
          }}
        >
          <div
            style={{
              display: "inline-block",
              padding: "6px 16px",
              background: "rgba(184,168,138,0.1)",
              border: "1px solid rgba(184,168,138,0.2)",
              borderRadius: 20,
              fontSize: 12,
              color: "#b8a88a",
              letterSpacing: "0.08em",
              textTransform: "uppercase",
              fontWeight: 600,
              marginBottom: 20,
            }}
          >
            Free Tool for Amazon Sellers
          </div>
          <h1
            style={{
              fontFamily: "'Playfair Display', serif",
              fontSize: "clamp(32px, 5vw, 48px)",
              fontWeight: 700,
              lineHeight: 1.15,
              margin: "0 0 16px",
              color: "#e8dcc8",
            }}
          >
            Amazon FBA<br />
            <span style={{ fontStyle: "italic", color: "#b8a88a" }}>Profit Calculator</span>
          </h1>
          <p
            style={{
              fontSize: 16,
              color: "rgba(255,255,255,0.5)",
              lineHeight: 1.6,
              maxWidth: 500,
              margin: "0 auto",
              fontWeight: 300,
            }}
          >
            Know your numbers before you launch. Calculate revenue, margins, and net profit per unit — 
            the same framework taught inside the LEVO A-Z Course.
          </p>
        </section>

        {/* Calculator */}
        <section
          style={{
            maxWidth: 900,
            margin: "0 auto 40px",
            padding: "0 20px",
            opacity: animateIn ? 1 : 0,
            transform: animateIn ? "translateY(0)" : "translateY(30px)",
            transition: "all 0.8s cubic-bezier(0.16, 1, 0.3, 1) 0.2s",
          }}
        >
          <div
            style={{
              background: "rgba(255,255,255,0.02)",
              border: "1px solid rgba(255,255,255,0.06)",
              borderRadius: 20,
              overflow: "hidden",
            }}
          >
            {/* Input Section */}
            <div style={{ display: "flex", flexWrap: "wrap" }}>
              {/* Left: Product & Sales */}
              <div style={{ flex: "1 1 280px", padding: "28px 28px 20px", borderRight: "1px solid rgba(255,255,255,0.04)" }}>
                <h3
                  style={{
                    fontFamily: "'Playfair Display', serif",
                    fontSize: 16,
                    fontWeight: 600,
                    color: "#e8dcc8",
                    marginBottom: 20,
                    paddingBottom: 10,
                    borderBottom: "1px solid rgba(184,168,138,0.15)",
                  }}
                >
                  Product & Sales
                </h3>
                <InputField
                  label="Selling Price per Unit"
                  prefix="$"
                  value={salesPrice}
                  onChange={setSalesPrice}
                  tooltip="The price your product is listed at on Amazon"
                />
                <InputField
                  label="Units Sold per Month"
                  suffix="units"
                  value={unitsSold}
                  onChange={setUnitsSold}
                  tooltip="Estimated monthly sales volume"
                />
                <InputField
                  label="COGS per Unit"
                  prefix="$"
                  value={cogsPerUnit}
                  onChange={setCogsPerUnit}
                  tooltip="Cost of goods sold: manufacturing or wholesale price per unit"
                />
              </div>

              {/* Right: Operating Expenses */}
              <div style={{ flex: "1 1 280px", padding: "28px 28px 20px" }}>
                <h3
                  style={{
                    fontFamily: "'Playfair Display', serif",
                    fontSize: 16,
                    fontWeight: 600,
                    color: "#e8dcc8",
                    marginBottom: 20,
                    paddingBottom: 10,
                    borderBottom: "1px solid rgba(184,168,138,0.15)",
                  }}
                >
                  Operating Expenses
                </h3>
                <InputField
                  label="Amazon Fees per Unit"
                  prefix="$"
                  value={amazonFees}
                  onChange={setAmazonFees}
                  tooltip="FBA fees, referral fees, etc. per unit"
                />
                <InputField
                  label="Shipping per Unit"
                  prefix="$"
                  value={shippingCost}
                  onChange={setShippingCost}
                  tooltip="Inbound shipping cost per unit to Amazon fulfillment center"
                />
                <InputField
                  label="Monthly Marketing"
                  prefix="$"
                  value={marketingCost}
                  onChange={setMarketingCost}
                  tooltip="PPC ads, promotions, and other marketing spend"
                />
                <InputField
                  label="Monthly Storage Fees"
                  prefix="$"
                  value={storageFees}
                  onChange={setStorageFees}
                  tooltip="Amazon FBA storage fees"
                />
                <InputField
                  label="Other Monthly Expenses"
                  prefix="$"
                  value={otherExpenses}
                  onChange={setOtherExpenses}
                  tooltip="Software tools, insurance, bookkeeping, etc."
                />
              </div>
            </div>

            {/* Results */}
            <div
              style={{
                padding: "24px 28px 28px",
                borderTop: "1px solid rgba(184,168,138,0.1)",
                background: "rgba(184,168,138,0.02)",
              }}
            >
              <h3
                style={{
                  fontFamily: "'Playfair Display', serif",
                  fontSize: 16,
                  fontWeight: 600,
                  color: "#e8dcc8",
                  marginBottom: 20,
                }}
              >
                Your Profit Breakdown
              </h3>

              {/* Key metrics row */}
              <div style={{ display: "flex", gap: 12, flexWrap: "wrap", marginBottom: 24 }}>
                <ResultCard label="Monthly Revenue" value={formatCurrency(totalRevenue)} />
                <ResultCard label="Net Profit" value={formatCurrency(netProfit)} highlight sub="per month" />
                <ResultCard label="Profit Margin" value={formatPercent(profitMargin)} />
                <ResultCard label="Profit / Unit" value={formatCurrency(profitPerUnit)} />
              </div>

              {/* Visual breakdown */}
              <div
                style={{
                  background: "rgba(0,0,0,0.2)",
                  borderRadius: 12,
                  padding: "20px 24px",
                  marginBottom: 16,
                }}
              >
                <ProfitBar label="Revenue" value={totalRevenue} max={totalRevenue} color="#b8a88a" />
                <ProfitBar label="Cost of Goods" value={totalCOGS} max={totalRevenue} color="#7a6a52" />
                <ProfitBar label="Amazon Fees" value={totalAmazonFees} max={totalRevenue} color="#5c5040" />
                <ProfitBar label="Shipping" value={totalShipping} max={totalRevenue} color="#4a4035" />
                <ProfitBar label="Marketing" value={marketingCost || 0} max={totalRevenue} color="#3d352e" />
                <ProfitBar label="Storage + Other" value={(storageFees || 0) + (otherExpenses || 0)} max={totalRevenue} color="#332e28" />
                <div style={{ height: 1, background: "rgba(184,168,138,0.15)", margin: "12px 0" }} />
                <ProfitBar
                  label="Net Profit"
                  value={Math.abs(netProfit)}
                  max={totalRevenue}
                  color={netProfit >= 0 ? "#8fbc8f" : "#bc6c6c"}
                />
              </div>

              {/* ROI callout */}
              <div
                style={{
                  display: "flex",
                  alignItems: "center",
                  justifyContent: "center",
                  gap: 24,
                  padding: "14px 20px",
                  background: "rgba(184,168,138,0.06)",
                  borderRadius: 10,
                  border: "1px solid rgba(184,168,138,0.1)",
                  flexWrap: "wrap",
                }}
              >
                <span style={{ fontSize: 13, color: "rgba(255,255,255,0.5)" }}>
                  Gross Profit: <strong style={{ color: "#e8dcc8" }}>{formatCurrency(grossProfit)}</strong>
                </span>
                <span style={{ fontSize: 13, color: "rgba(255,255,255,0.5)" }}>
                  Total Expenses: <strong style={{ color: "#e8dcc8" }}>{formatCurrency(totalOpEx)}</strong>
                </span>
                <span style={{ fontSize: 13, color: "rgba(255,255,255,0.5)" }}>
                  ROI: <strong style={{ color: roiPercent >= 0 ? "#8fbc8f" : "#bc6c6c" }}>{formatPercent(roiPercent)}</strong>
                </span>
              </div>
            </div>
          </div>
        </section>

        {/* CTA Section */}
        <section
          style={{
            textAlign: "center",
            padding: "40px 24px 50px",
            maxWidth: 620,
            margin: "0 auto",
          }}
        >
          <div
            style={{
              width: 48,
              height: 1,
              background: "linear-gradient(90deg, transparent, #b8a88a, transparent)",
              margin: "0 auto 28px",
            }}
          />
          <h2
            style={{
              fontFamily: "'Playfair Display', serif",
              fontSize: "clamp(22px, 4vw, 32px)",
              fontWeight: 600,
              color: "#e8dcc8",
              marginBottom: 14,
              lineHeight: 1.3,
            }}
          >
            Numbers are just the start.
          </h2>
          <p style={{ fontSize: 15, color: "rgba(255,255,255,0.45)", lineHeight: 1.7, marginBottom: 28, fontWeight: 300 }}>
            The LEVO A-Z Guide covers everything from product sourcing and supplier negotiation 
            to listing optimization and PPC mastery — so you can turn these numbers into real revenue.
          </p>
          <button
            onClick={scrollToPlans}
            style={{
              background: "linear-gradient(135deg, #b8a88a, #9a8a6e)",
              color: "#0c0b0a",
              border: "none",
              padding: "14px 36px",
              borderRadius: 10,
              fontSize: 14,
              fontWeight: 600,
              fontFamily: "'Outfit', sans-serif",
              letterSpacing: "0.06em",
              textTransform: "uppercase",
              cursor: "pointer",
              transition: "all 0.3s",
              boxShadow: "0 4px 20px rgba(184,168,138,0.2)",
            }}
            onMouseEnter={(e) => {
              e.target.style.transform = "translateY(-2px)";
              e.target.style.boxShadow = "0 6px 28px rgba(184,168,138,0.3)";
            }}
            onMouseLeave={(e) => {
              e.target.style.transform = "translateY(0)";
              e.target.style.boxShadow = "0 4px 20px rgba(184,168,138,0.2)";
            }}
          >
            Explore Course Plans
          </button>
          <p style={{ fontSize: 12, color: "rgba(255,255,255,0.25)", marginTop: 12 }}>
            Lifetime access &middot; Self-paced &middot; Certificate included
          </p>
        </section>

        {/* Glossary */}
        <section style={{ maxWidth: 900, margin: "0 auto 50px", padding: "0 20px" }}>
          <div
            style={{
              background: "rgba(255,255,255,0.02)",
              border: "1px solid rgba(255,255,255,0.06)",
              borderRadius: 16,
              padding: "28px 28px",
            }}
          >
            <h3
              style={{
                fontFamily: "'Playfair Display', serif",
                fontSize: 18,
                fontWeight: 600,
                color: "#e8dcc8",
                marginBottom: 20,
              }}
            >
              Key Terms Every Amazon Seller Should Know
            </h3>
            {[
              { term: "Revenue", def: "Total money received from sales before any expenses are deducted." },
              { term: "COGS", def: "Cost of Goods Sold — the direct cost to produce or purchase each unit you sell." },
              { term: "Gross Profit", def: "Revenue minus COGS. Your profit before operating expenses." },
              { term: "Operating Expenses", def: "Business costs not directly tied to production: Amazon fees, marketing, shipping, storage." },
              { term: "Net Profit", def: "What's left after ALL expenses. Your true bottom line." },
              { term: "Profit Margin", def: "Net profit as a percentage of revenue. Higher is better — aim for 25%+ on Amazon." },
              { term: "ROI", def: "Return on Investment — how much profit you make relative to your product cost." },
            ].map(({ term, def }, i) => (
              <div
                key={term}
                style={{
                  display: "flex",
                  gap: 16,
                  padding: "12px 0",
                  borderBottom: i < 6 ? "1px solid rgba(255,255,255,0.04)" : "none",
                  alignItems: "baseline",
                }}
              >
                <span
                  style={{
                    minWidth: 120,
                    fontSize: 13,
                    fontWeight: 600,
                    color: "#b8a88a",
                    letterSpacing: "0.03em",
                  }}
                >
                  {term}
                </span>
                <span style={{ fontSize: 13, color: "rgba(255,255,255,0.5)", lineHeight: 1.5 }}>{def}</span>
              </div>
            ))}
          </div>
        </section>

        {/* Plans */}
        {showPlans && (
          <section ref={plansRef} style={{ maxWidth: 1000, margin: "0 auto 60px", padding: "0 20px" }}>
            <div style={{ textAlign: "center", marginBottom: 36 }}>
              <h2
                style={{
                  fontFamily: "'Playfair Display', serif",
                  fontSize: "clamp(24px, 4vw, 36px)",
                  fontWeight: 700,
                  color: "#e8dcc8",
                  marginBottom: 10,
                }}
              >
                A-Z Guide to Amazon Business
              </h2>
              <p style={{ fontSize: 14, color: "rgba(255,255,255,0.4)" }}>Choose your plan. Perfect for beginners.</p>
            </div>
            <div style={{ display: "flex", gap: 20, flexWrap: "wrap", justifyContent: "center" }}>
              {PLANS.map((plan, idx) => (
                <div
                  key={plan.name}
                  style={{
                    flex: "1 1 260px",
                    maxWidth: 310,
                    background: idx === 1
                      ? "linear-gradient(135deg, rgba(184,168,138,0.12), rgba(184,168,138,0.04))"
                      : "rgba(255,255,255,0.02)",
                    border: idx === 1 ? "1px solid rgba(184,168,138,0.3)" : "1px solid rgba(255,255,255,0.06)",
                    borderRadius: 16,
                    padding: "28px 24px",
                    position: "relative",
                    display: "flex",
                    flexDirection: "column",
                  }}
                >
                  {plan.tag && (
                    <div
                      style={{
                        position: "absolute",
                        top: -10,
                        left: "50%",
                        transform: "translateX(-50%)",
                        background: "linear-gradient(135deg, #b8a88a, #9a8a6e)",
                        color: "#0c0b0a",
                        fontSize: 10,
                        fontWeight: 700,
                        padding: "4px 14px",
                        borderRadius: 12,
                        letterSpacing: "0.06em",
                        textTransform: "uppercase",
                      }}
                    >
                      {plan.tag}
                    </div>
                  )}
                  <h4
                    style={{
                      fontFamily: "'Playfair Display', serif",
                      fontSize: 20,
                      fontWeight: 600,
                      color: "#e8dcc8",
                      marginBottom: 4,
                    }}
                  >
                    {plan.name} Plan
                  </h4>
                  <div
                    style={{
                      fontSize: 32,
                      fontFamily: "'Playfair Display', serif",
                      fontWeight: 700,
                      color: "#fff",
                      marginBottom: 4,
                    }}
                  >
                    {plan.price}
                  </div>
                  <div style={{ fontSize: 12, color: "rgba(255,255,255,0.35)", marginBottom: 20 }}>Lifetime Access</div>
                  <div style={{ flex: 1 }}>
                    {plan.features.map((f) => (
                      <div
                        key={f}
                        style={{
                          display: "flex",
                          gap: 10,
                          alignItems: "flex-start",
                          marginBottom: 10,
                          fontSize: 13,
                          color: "rgba(255,255,255,0.6)",
                          lineHeight: 1.5,
                        }}
                      >
                        <span style={{ color: "#b8a88a", fontSize: 14, marginTop: 1 }}>+</span>
                        <span>{f}</span>
                      </div>
                    ))}
                  </div>
                  <a
                    href="https://www.levoaz.com/plans-pricing"
                    target="_blank"
                    rel="noopener"
                    style={{
                      display: "block",
                      textAlign: "center",
                      marginTop: 20,
                      padding: "12px 20px",
                      borderRadius: 8,
                      fontSize: 13,
                      fontWeight: 600,
                      letterSpacing: "0.06em",
                      textTransform: "uppercase",
                      textDecoration: "none",
                      transition: "all 0.3s",
                      background: idx === 1 ? "linear-gradient(135deg, #b8a88a, #9a8a6e)" : "transparent",
                      color: idx === 1 ? "#0c0b0a" : "#b8a88a",
                      border: idx === 1 ? "none" : "1px solid rgba(184,168,138,0.3)",
                    }}
                  >
                    Select
                  </a>
                </div>
              ))}
            </div>
            <div style={{ textAlign: "center", marginTop: 20 }}>
              <p style={{ fontSize: 12, color: "rgba(255,255,255,0.3)" }}>
                Webinar Bonus: Weekly Live Training &middot; Access to Levo AZ AI
              </p>
            </div>
          </section>
        )}

        {/* Footer */}
        <footer
          style={{
            textAlign: "center",
            padding: "30px 24px 40px",
            borderTop: "1px solid rgba(255,255,255,0.04)",
          }}
        >
          <div style={{ fontSize: 13, color: "rgba(255,255,255,0.25)", marginBottom: 8, fontFamily: "'Outfit', sans-serif" }}>
            &copy; 2026 LEVO AZ &middot;{" "}
            <a href="https://www.levoaz.com" target="_blank" rel="noopener" style={{ color: "#b8a88a", textDecoration: "none" }}>
              levoaz.com
            </a>
          </div>
          <div style={{ fontSize: 11, color: "rgba(255,255,255,0.15)" }}>
            Empowering Dreams, Unleashing Freedom: Live Life Unscripted
          </div>
        </footer>
      </div>
    </div>
  );
}`