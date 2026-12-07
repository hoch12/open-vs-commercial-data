# Free to Use or Pay to Trust? Evaluating Commercial vs. Open Data

An analytical framework and practical comparison evaluating **Open Data** vs. **Commercial Data Feeds** across data quality (ISO/IEC 25012), licensing, SLAs, EU regulations (HVD & EU Data Act), and Total Cost of Ownership (TCO).

📄 **[Read the Full Research Paper (PDF)](./Free_to_Use_or_Pay_to_Trust_Data_Procurement.pdf)**

---

## 🎯 Core Problem
Downloading a public government registry (such as Czech ARES or OpenStreetMap) costs zero money in license fees, yet preparing raw files for production often consumes days of engineering labor[cite: 16, 20]. Broken encodings, missing identifiers, rate limits, and unannounced schema changes create hidden operational expenses[cite: 16, 20, 21]:

$$TCO = C_{license} + C_{ingestion} + C_{cleaning} + C_{maintenance} + C_{compliance}$$

This project provides a **6-criterion evaluation matrix** and **operational procurement thresholds** to help data analysts, engineers, and product teams decide when free open data is enough—and when paying for commercial APIs (e.g., Dun & Bradstreet, Merk, Google Maps Platform) or a hybrid setup is justified[cite: 16, 20, 24].

---

## 📊 Operational Procurement Decision Matrix

| Decision Factor | Use Open Data When... | Use Commercial Data When... | Use a Hybrid Setup When... |
| :--- | :--- | :--- | :--- |
| **1. Uptime & Latency** | Batch jobs or internal analytics can tolerate portal downtime[cite: 24]. | Customer apps need sub-second latency and enforceable SLAs[cite: 24]. | Open reference data is cached locally, with paid APIs as fallback[cite: 24]. |
| **2. Data Enrichment** | Raw statutory IDs or baseline map shapes fit internal tables[cite: 24]. | Workflows need credit scores, cleaned contacts, or company graphs[cite: 24]. | Open IDs (such as IČO) anchor records; paid APIs enrich key accounts[cite: 24]. |
| **3. Caching & Resale** | Derived records or coordinates must be stored or shared[cite: 24]. | Records stay strictly inside internal tools without external resale[cite: 24]. | Open feeds power public map layers; commercial feeds stay internal[cite: 24]. |
| **4. Engineering Time** | Engineers have spare capacity, or traffic fits free API caps[cite: 24]. | Developer time is scarce and subscription fees cost less than repairs[cite: 24]. | Automated pipelines pull free HVDs in bulk; paid APIs handle edge cases[cite: 24]. |

---

