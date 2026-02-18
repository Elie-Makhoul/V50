==============================================================================
V50 PROJECT - BIG DATA 0607
==============================================================================

Project Files                                # V50 Project Folder
│
├── data/                                    # Raw and holdout data files
│   ├── orders.parquet                       # Transactional order data
│   ├── order_items.parquet                  # Item-level details for each order
│   ├── products.parquet                     # Product catalog information
│   ├── website_sessions.parquet             # User session identifiers
│   ├── website_pageviews.parquet            # Raw web traffic logs
│   │
│   └── holdout/                             # Evaluation datasets
│       ├── website_pageviews_holdout.parquet  # Raw web traffic logs holdout
│       └── website_sessions_holdout.parquet   # User session identifiers holdout
│
├── docs/                                    # Project documentation and results
│   ├── project_description.pdf              # Technical requirements and scope
│   ├── presentation.pdf                     # Executive summary and findings
│   └── business_case_V50.xlsx               # Business case summary
│
├── output/                                  # Generated results
│   └── prediction.csv
│                                            # Exported predictions or basetable
│
└── src/                                     # Development scripts
    └── V50.ipynb                            # Main PySpark analysis and modeling notebook
