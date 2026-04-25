cat > README.md << 'EOF'

# Payment Analytics Data Warehouse

A production-grade payment analytics data warehouse built with dbt Fusion and Google BigQuery.

## Tech Stack

- **Transformation**: dbt Fusion
- **Warehouse**: Google BigQuery
- **Source**: bigquery-public-data.thelook_ecommerce
- **Version Control**: GitHub
- **CI/CD**: GitHub Actions (coming soon)
- **Observability**: Elementary (coming soon)

## Architecture

Raw source data → Staging models → Dimension tables → Fact table (star schema)

## Models

### Staging

- stg_order_items
- stg_orders
- stg_users
- stg_products

### Marts

- dim_users
- dim_products
- dim_date
- dim_status
- fact_payments

## Status

🟡 In progress
EOF
