# Beauty Beyond the Platform

**Sephora vs. Amazon skincare reviews** | BUS 32120 Final Project, Fall 2026

**Question:** for skincare brands sold on both Sephora and Amazon, how do review ratings, review themes and review characteristics differ across the two channels?

**Audience:** beauty brand managers and e-commerce category managers who need to know whether a rating earned on one channel carries over to the other.

## Main findings
- **Ratings:** Amazon's mean rating is lower (4.05 vs. 4.26 stars). The gap has a product-clustered 95% interval that excludes zero, even though Amazon's five-star share is similar (64.9% vs. 63.0%). Amazon ratings are more polarized: 15.0% of Amazon reviews are one star vs. 6.2% on Sephora.
- **Where the gap is:** it is concentrated in serums and treatments and in moisturizers. Cleansers rate higher on Amazon.
- **Themes:** after adjusting for review length and clustering by product, only hydration is mentioned clearly less often on Amazon, and price or value is mentioned more often.
- **Models:** linear and logistic regressions explain little (test R-squared 0.02, ROC-AUC 0.57), so review features alone do not predict a rating.
- **Caution:** the Amazon sample is small (1,149 reviews vs. 468,771 on Sephora), so brand-level gaps are suggestive, not established.

## Files
| File | What it is |
|---|---|
| `Beauty_Beyond_the_Platform_Final_Project.ipynb` | Main Python analysis: introduction, data audit, EDA, feature engineering, two models, conclusion. Part 1 is the Sephora midterm baseline; Part 2 is the Sephora vs. Amazon final. |
| `Beauty_Beyond_the_Platform_SQL_Analysis.ipynb` | 15 commented SQL queries (joins, window functions, group by, subqueries) run in SQLite, with outputs and notes. |
| `beauty_beyond_platform_queries.sql` | The same 15 queries as a plain SQL file. |
| `comparison_reviews_for_sql.csv.gz`, `product_dim_for_sql.csv` | Inputs of the SQL notebook, exported by the Python notebook (Section 9). |
| `amazon_screening_audit.csv` | Every Amazon product kept from an overlapping brand, with its title, for manual review. |
| `Beauty_Beyond_the_Platform_Presentation.pdf` | Slides used in class (add after the presentation). |
| `requirements.txt`, `.gitignore` | Python packages; large downloads that are not stored in the repository. |

## How to run
1. `pip install -r requirements.txt`
2. Open the Python notebook and choose **Kernel > Restart & Run All**. It downloads the Sephora data from Kaggle and the Amazon *All_Beauty* files, then caches them (`sephora_data.zip`, `amazon_data/`). If a download is refused, save the file by hand as the notebook describes. The first run takes longer because of the downloads.
3. Open `amazon_screening_audit.csv` and read the titles. If a product is not skincare, add its `parent_asin` to `amazon_skincare_exclusions` (Part 2, Section 2) and re-run from that cell.
4. Section 9 writes the two SQL input files. Open the SQL notebook in the same folder and run all cells. If the exported files change, re-run the SQL notebook.

Tested with pandas 2.2 and 3.x. The notebook needs a few GB of memory because it holds about a million review texts.

## Data sources
- Nady Inky, *Sephora Products and Skincare Reviews*, Kaggle: https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews
- McAuley Lab, *Amazon Reviews 2023* (All_Beauty), Hugging Face: https://huggingface.co/datasets/McAuley-Lab/Amazon-Reviews-2023

The raw downloads are not stored in this repository. Check each dataset's page for its license.

## Notes and limitations
- Brand-level comparisons do not mean identical products are compared. Findings are descriptive, not causal.
- Amazon skincare products are identified by rules on product titles, with a short manual exclusion list. A few non-skincare items may remain.
- The review samples are not the platforms' full rating populations (see SQL Q5).
- Reviewer identifiers are not exported.
