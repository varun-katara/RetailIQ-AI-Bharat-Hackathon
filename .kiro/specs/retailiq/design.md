# Design Document: RetailIQ

## Overview

RetailIQ is a cloud-native AI platform built on AWS that provides demand forecasting, inventory optimization, and market intelligence for small retailers in Bharat. The system follows a microservices architecture with serverless components for scalability and cost-efficiency.

The platform ingests sales data via CSV uploads, processes it through ML pipelines for forecasting and anomaly detection, and exposes insights through a web dashboard and conversational AI copilot. The architecture emphasizes responsible AI practices, regional customization, and data security.

### Key Design Principles

1. **Serverless-First**: Use AWS Lambda and managed services to minimize operational overhead
2. **ML Pipeline Automation**: Automated model training, evaluation, and deployment
3. **Regional Awareness**: Built-in support for Bharat-specific festivals, seasonality, and cultural context
4. **Responsible AI**: Transparency, explainability, and bias monitoring in all AI components
5. **API-First**: All functionality accessible via REST APIs for integration flexibility

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "User Layer"
        UI[Web Dashboard]
        API_Client[API Clients]
        Copilot[AI Copilot Chat]
    end
    
    subgraph "API Gateway Layer"
        APIGW[API Gateway]
    end
    
    subgraph "Application Layer"
        DataIngest[Data Ingestion Lambda]
        Forecast[Forecasting Lambda]
        Inventory[Inventory Optimizer Lambda]
        Market[Market Intelligence Lambda]
        Anomaly[Anomaly Detection Lambda]
        Chat[Copilot Lambda]
    end
    
    subgraph "ML Layer"
        SageMaker[SageMaker Training & Endpoints]
        Bedrock[Amazon Bedrock LLM]
    end
    
    subgraph "Data Layer"
        S3_Raw[S3 Raw Data]
        S3_Processed[S3 Processed Data]
        S3_Models[S3 Model Artifacts]
        DynamoDB[DynamoDB Metadata]
    end
    
    subgraph "Monitoring"
        CloudWatch[CloudWatch Logs & Metrics]
    end
    
    UI --> APIGW
    API_Client --> APIGW
    Copilot --> APIGW
    
    APIGW --> DataIngest
    APIGW --> Forecast
    APIGW --> Inventory
    APIGW --> Market
    APIGW --> Anomaly
    APIGW --> Chat
    
    DataIngest --> S3_Raw
    DataIngest --> S3_Processed
    DataIngest --> SageMaker
    
    Forecast --> SageMaker
    Forecast --> S3_Processed
    Forecast --> DynamoDB
    
    Inventory --> S3_Processed
    Inventory --> DynamoDB
    
    Market --> S3_Processed
    Market --> DynamoDB
    
    Anomaly --> SageMaker
    Anomaly --> S3_Processed
    
    Chat --> Bedrock
    Chat --> DynamoDB
    Chat --> S3_Processed
    
    SageMaker --> S3_Models
    
    DataIngest --> CloudWatch
    Forecast --> CloudWatch
    Inventory --> CloudWatch
    Market --> CloudWatch
    Anomaly --> CloudWatch
    Chat --> CloudWatch
```

### Data Flow

```mermaid
sequenceDiagram
    participant User
    participant API_Gateway
    participant DataIngest_Lambda
    participant S3
    participant SageMaker
    participant Forecast_Lambda
    participant Copilot_Lambda
    participant Bedrock
    
    User->>API_Gateway: Upload CSV
    API_Gateway->>DataIngest_Lambda: POST /data/upload
    DataIngest_Lambda->>DataIngest_Lambda: Validate CSV
    DataIngest_Lambda->>S3: Store raw data
    DataIngest_Lambda->>DataIngest_Lambda: Transform & clean
    DataIngest_Lambda->>S3: Store processed data
    DataIngest_Lambda->>SageMaker: Trigger training (if needed)
    SageMaker->>S3: Store model artifacts
    DataIngest_Lambda->>User: Upload confirmation
    
    User->>API_Gateway: Request forecast
    API_Gateway->>Forecast_Lambda: GET /forecast?horizon=30
    Forecast_Lambda->>S3: Load processed data
    Forecast_Lambda->>SageMaker: Invoke endpoint
    SageMaker->>Forecast_Lambda: Return predictions
    Forecast_Lambda->>S3: Store forecast results
    Forecast_Lambda->>User: Return forecast with confidence intervals
    
    User->>API_Gateway: Ask copilot question
    API_Gateway->>Copilot_Lambda: POST /copilot/chat
    Copilot_Lambda->>S3: Retrieve relevant data
    Copilot_Lambda->>Bedrock: Generate response with context
    Bedrock->>Copilot_Lambda: Return LLM response
    Copilot_Lambda->>User: Return conversational answer
```

## Components and Interfaces

### 1. Data Ingestion Service

**Responsibility**: Validate, transform, and store sales data; trigger ML pipeline when needed.

**Interface**:
```python
class DataIngestionService:
    def upload_sales_data(csv_file: File, user_id: str) -> UploadResult:
        """
        Validates and stores sales data from CSV upload.
        
        Args:
            csv_file: CSV file with columns [product_id, product_name, quantity, price, date, region]
            user_id: Authenticated user identifier
            
        Returns:
            UploadResult with status, record_count, and any validation errors
            
        Validates: Requirements 1.1, 1.3, 1.4, 1.5
        """
        pass
    
    def trigger_model_training(user_id: str, data_volume_increase: float) -> TrainingJob:
        """
        Initiates SageMaker training job if data volume threshold is met.
        
        Args:
            user_id: User identifier
            data_volume_increase: Percentage increase in data volume
            
        Returns:
            TrainingJob with job_id and status
            
        Validates: Requirements 7.1, 7.2
        """
        pass
```

**Implementation Details**:
- Lambda function triggered by API Gateway POST request
- Validates CSV schema using pandas DataFrame validation
- Parses dates using dateutil.parser with multiple format support
- Deduplicates records based on (product_id, date) composite key
- Stores raw data in S3 bucket: `s3://retailiq-raw-data/{user_id}/{timestamp}/`
- Transforms data: handles missing values, normalizes product names, validates numeric ranges
- Stores processed data in Parquet format: `s3://retailiq-processed-data/{user_id}/sales_data.parquet`
- Checks data volume increase and triggers SageMaker training if threshold exceeded

### 2. Demand Forecasting Service

**Responsibility**: Generate demand predictions using Prophet/XGBoost models with regional factors.

**Interface**:
```python
class DemandForecastingService:
    def generate_forecast(user_id: str, product_ids: List[str], horizon: int) -> ForecastResult:
        """
        Generates demand forecasts for specified products and time horizon.
        
        Args:
            user_id: User identifier
            product_ids: List of product IDs to forecast (empty list = all products)
            horizon: Forecast period in days (7, 14, or 30)
            
        Returns:
            ForecastResult with predictions, confidence intervals, and metadata
            
        Validates: Requirements 2.1, 2.2, 2.3, 2.5, 2.6
        """
        pass
    
    def get_regional_factors(region: str, start_date: date, end_date: date) -> RegionalFactors:
        """
        Retrieves festival dates and seasonal patterns for a region.
        
        Args:
            region: Region/state identifier
            start_date: Start of forecast period
            end_date: End of forecast period
            
        Returns:
            RegionalFactors with festival dates and seasonal multipliers
            
        Validates: Requirements 2.2, 11.1, 11.2
        """
        pass
```

**Implementation Details**:
- Lambda function with 3GB memory and 5-minute timeout
- Invokes SageMaker endpoint for Prophet/XGBoost models
- For data < 60 days: uses simple moving average (7-day window) with warning flag
- Incorporates regional factors as external regressors in Prophet model
- Festival calendar includes: Diwali, Holi, Eid, Pongal, Durga Puja, Christmas, New Year
- Returns predictions with 80% and 95% confidence intervals
- Stores forecast results in S3 and metadata in DynamoDB for caching
- Calculates MAPE on recent historical data for accuracy reporting

### 3. Inventory Optimization Service

**Responsibility**: Calculate reorder points, stockout risk scores, and generate recommendations.

**Interface**:
```python
class InventoryOptimizationService:
    def calculate_reorder_recommendations(user_id: str, current_inventory: Dict[str, int]) -> List[ReorderRecommendation]:
        """
        Generates inventory reorder recommendations with risk scores.
        
        Args:
            user_id: User identifier
            current_inventory: Dict mapping product_id to current stock level
            
        Returns:
            List of ReorderRecommendation sorted by stockout risk (highest first)
            
        Validates: Requirements 3.1, 3.2, 3.3, 3.4, 3.5
        """
        pass
    
    def calculate_stockout_risk(product_id: str, current_stock: int, forecast: ForecastResult, lead_time_days: int) -> float:
        """
        Calculates stockout risk score (0-100) for a product.
        
        Args:
            product_id: Product identifier
            current_stock: Current inventory level
            forecast: Demand forecast for the product
            lead_time_days: Supplier lead time in days
            
        Returns:
            Risk score from 0 (no risk) to 100 (certain stockout)
            
        Validates: Requirements 3.1, 3.5
        """
        pass
```

**Implementation Details**:
- Lambda function that retrieves forecasts from S3/DynamoDB cache
- Stockout risk calculation:
  - `risk_score = 100 * (1 - (current_stock / (forecast_demand + safety_stock)))`
  - Safety stock = 1.65 * std_dev(forecast) for 95% service level
- Reorder point calculation: `ROP = (avg_daily_demand * lead_time) + safety_stock`
- Reorder quantity: Economic Order Quantity (EOQ) or forecast demand for lead time + review period
- Flags products with risk > 70 as high-priority
- Returns recommendations sorted by risk score descending

### 4. Market Intelligence Service

**Responsibility**: Analyze sales trends, identify top products, and provide category insights.

**Interface**:
```python
class MarketIntelligenceService:
    def get_top_products(user_id: str, time_period: str, limit: int = 10) -> List[ProductMetrics]:
        """
        Returns top products by revenue for specified time period.
        
        Args:
            user_id: User identifier
            time_period: Time range ('7d', '30d', '90d', 'custom')
            limit: Number of top products to return
            
        Returns:
            List of ProductMetrics with revenue, units_sold, growth_rate
            
        Validates: Requirements 4.1, 4.4
        """
        pass
    
    def analyze_trends(user_id: str, region: Optional[str] = None) -> TrendAnalysis:
        """
        Identifies products with increasing/decreasing sales velocity.
        
        Args:
            user_id: User identifier
            region: Optional region filter
            
        Returns:
            TrendAnalysis with trending_up, trending_down, and stable products
            
        Validates: Requirements 4.2, 4.5
        """
        pass
    
    def get_category_performance(user_id: str, time_period: str) -> List[CategoryMetrics]:
        """
        Aggregates sales metrics by product category.
        
        Args:
            user_id: User identifier
            time_period: Time range for analysis
            
        Returns:
            List of CategoryMetrics with revenue, units, growth_rate
            
        Validates: Requirements 4.3, 4.4
        """
        pass
```

**Implementation Details**:
- Lambda function that queries processed data from S3 using AWS Athena or direct Parquet reading
- Top products: Aggregates revenue = sum(quantity * price) grouped by product_id
- Trend analysis: Calculates linear regression slope on daily sales over 30-day window
  - Trending up: slope > 0 and p-value < 0.05
  - Trending down: slope < 0 and p-value < 0.05
- Category performance: Groups by product category (extracted from product_name or metadata)
- Growth rate: `((current_period - previous_period) / previous_period) * 100`
- Caches results in DynamoDB with 1-hour TTL

### 5. Anomaly Detection Service

**Responsibility**: Identify unusual sales patterns using Isolation Forest algorithm.

**Interface**:
```python
class AnomalyDetectionService:
    def detect_anomalies(user_id: str, lookback_days: int = 30) -> List[Anomaly]:
        """
        Detects sales anomalies (spikes and drops) in recent data.
        
        Args:
            user_id: User identifier
            lookback_days: Number of days to analyze
            
        Returns:
            List of Anomaly objects with date, product, type, magnitude, context
            
        Validates: Requirements 5.1, 5.2, 5.3, 5.4, 5.5
        """
        pass
    
    def group_related_anomalies(anomalies: List[Anomaly]) -> List[AnomalyPattern]:
        """
        Groups anomalies occurring within 7 days for the same product.
        
        Args:
            anomalies: List of detected anomalies
            
        Returns:
            List of AnomalyPattern with grouped anomalies and pattern description
            
        Validates: Requirements 5.5
        """
        pass
```

**Implementation Details**:
- Lambda function that invokes SageMaker Isolation Forest endpoint
- Features for anomaly detection: daily_sales, day_of_week, is_weekend, is_festival
- Anomaly threshold: contamination parameter = 0.05 (5% of data expected to be anomalies)
- Spike detection: sales > mean + 2*std_dev
- Drop detection: sales < mean - 2*std_dev
- Context generation: Checks for nearby festivals, weekends, or historical patterns
- Groups anomalies by product_id within 7-day windows
- Stores anomaly history in DynamoDB for pattern tracking

### 6. AI Copilot Service

**Responsibility**: Process natural language queries and generate conversational insights using Amazon Bedrock.

**Interface**:
```python
class AICopilotService:
    def process_query(user_id: str, query: str, conversation_history: List[Message]) -> CopilotResponse:
        """
        Processes natural language query and returns actionable insights.
        
        Args:
            user_id: User identifier
            query: Natural language question from user
            conversation_history: Previous messages in conversation
            
        Returns:
            CopilotResponse with answer, data_sources, confidence_level
            
        Validates: Requirements 6.1, 6.2, 6.3, 6.4, 6.5, 6.6
        """
        pass
    
    def retrieve_context(user_id: str, query: str) -> ContextData:
        """
        Retrieves relevant data from forecasts, inventory, and market intelligence.
        
        Args:
            user_id: User identifier
            query: User's question
            
        Returns:
            ContextData with relevant metrics and insights
            
        Validates: Requirements 6.2, 6.3
        """
        pass
```

**Implementation Details**:
- Lambda function with 10GB memory for LLM processing
- Uses Amazon Bedrock with Claude 3 Sonnet model
- Query classification: Uses intent detection to route to appropriate data sources
  - Inventory queries → Inventory Optimization Service
  - Trend queries → Market Intelligence Service
  - Anomaly queries → Anomaly Detection Service
- Context retrieval: Fetches last 7 days of relevant data
- Prompt engineering:
  ```
  You are RetailIQ, an AI assistant for small retailers in India. 
  Answer questions about inventory, sales, and market trends using the provided data.
  Use simple, business-friendly language. Include specific numbers and recommendations.
  If data is insufficient, clearly state limitations.
  
  Context: {retrieved_data}
  Question: {user_query}
  ```
- Content filtering: Enables Bedrock guardrails to block inappropriate content
- Response includes: answer text, data sources used, confidence level (high/medium/low)
- Logs all interactions to S3 for audit trail

### 7. ML Model Training Pipeline

**Responsibility**: Automate training, evaluation, and deployment of forecasting and anomaly detection models.

**Interface**:
```python
class MLTrainingPipeline:
    def train_forecast_model(user_id: str, algorithm: str) -> ModelArtifact:
        """
        Trains demand forecasting model using SageMaker.
        
        Args:
            user_id: User identifier
            algorithm: 'prophet' or 'xgboost'
            
        Returns:
            ModelArtifact with model_uri, metrics, and version
            
        Validates: Requirements 7.2, 7.3
        """
        pass
    
    def evaluate_model(model_artifact: ModelArtifact, test_data: DataFrame) -> ModelMetrics:
        """
        Evaluates model performance using MAPE and other metrics.
        
        Args:
            model_artifact: Trained model to evaluate
            test_data: Holdout test dataset
            
        Returns:
            ModelMetrics with MAPE, RMSE, MAE
            
        Validates: Requirements 7.3
        """
        pass
    
    def deploy_model(model_artifact: ModelArtifact, current_model: Optional[ModelArtifact]) -> Deployment:
        """
        Deploys model to SageMaker endpoint if performance is better.
        
        Args:
            model_artifact: New model to deploy
            current_model: Currently deployed model (if any)
            
        Returns:
            Deployment with endpoint_name, status, rollback_uri
            
        Validates: Requirements 7.4, 7.5, 7.6
        """
        pass
```

**Implementation Details**:
- SageMaker Training Job configuration:
  - Instance type: ml.m5.xlarge for training
  - Prophet: Uses built-in Prophet container
  - XGBoost: Uses SageMaker XGBoost algorithm
- Training data split: 80% train, 20% test
- Hyperparameter tuning: Uses SageMaker Automatic Model Tuning
  - Prophet: seasonality_mode, changepoint_prior_scale
  - XGBoost: max_depth, learning_rate, n_estimators
- Model evaluation metrics:
  - MAPE (Mean Absolute Percentage Error) - primary metric
  - RMSE (Root Mean Squared Error)
  - MAE (Mean Absolute Error)
- Deployment strategy:
  - Compare new model MAPE with current model
  - Deploy if new MAPE < current MAPE
  - Use SageMaker endpoint with auto-scaling (1-3 instances)
  - Store previous model in S3 with 30-day retention
- Error handling: CloudWatch alarms for training failures, automatic rollback on deployment errors

## Data Models

### Sales Data Schema

```python
@dataclass
class SalesRecord:
    product_id: str          # Unique product identifier
    product_name: str        # Human-readable product name
    quantity: int            # Units sold (must be > 0)
    price: float             # Unit price in INR (must be > 0)
    date: datetime           # Transaction date
    region: str              # State or region code
    user_id: str             # Owner of the data
    created_at: datetime     # Record creation timestamp
```

### Forecast Result Schema

```python
@dataclass
class ForecastResult:
    user_id: str
    product_id: str
    forecast_date: datetime
    horizon_days: int
    predictions: List[DailyPrediction]  # One per day in horizon
    model_version: str
    accuracy_mape: float
    generated_at: datetime

@dataclass
class DailyPrediction:
    date: datetime
    predicted_quantity: float
    lower_bound: float       # 80% confidence interval
    upper_bound: float       # 80% confidence interval
    lower_bound_95: float    # 95% confidence interval
    upper_bound_95: float    # 95% confidence interval
```

### Reorder Recommendation Schema

```python
@dataclass
class ReorderRecommendation:
    product_id: str
    product_name: str
    current_stock: int
    reorder_point: int
    recommended_quantity: int
    stockout_risk_score: float  # 0-100
    priority: str               # 'high', 'medium', 'low'
    lead_time_days: int
    estimated_stockout_date: Optional[datetime]
    reasoning: str              # Explanation for recommendation
```

### Anomaly Schema

```python
@dataclass
class Anomaly:
    anomaly_id: str
    user_id: str
    product_id: str
    product_name: str
    date: datetime
    anomaly_type: str        # 'spike' or 'drop'
    actual_sales: float
    expected_sales: float
    deviation_magnitude: float  # Number of standard deviations
    potential_causes: List[str]  # e.g., ['nearby_festival', 'weekend']
    detected_at: datetime

@dataclass
class AnomalyPattern:
    pattern_id: str
    product_id: str
    anomalies: List[Anomaly]
    pattern_description: str
    start_date: datetime
    end_date: datetime
```

### Market Intelligence Schemas

```python
@dataclass
class ProductMetrics:
    product_id: str
    product_name: str
    revenue: float
    units_sold: int
    growth_rate: float       # Percentage
    rank: int                # Position in top products list
    time_period: str

@dataclass
class CategoryMetrics:
    category_name: str
    revenue: float
    units_sold: int
    growth_rate: float
    product_count: int
    top_product: str

@dataclass
class TrendAnalysis:
    trending_up: List[ProductMetrics]
    trending_down: List[ProductMetrics]
    stable: List[ProductMetrics]
    analysis_period: str
    region: Optional[str]
```

### API Response Schemas

```python
@dataclass
class UploadResult:
    status: str              # 'success' or 'error'
    record_count: int
    validation_errors: List[str]
    upload_id: str
    processing_time_ms: int

@dataclass
class CopilotResponse:
    answer: str
    data_sources: List[str]  # e.g., ['forecast_service', 'market_intelligence']
    confidence_level: str    # 'high', 'medium', 'low'
    suggested_actions: List[str]
    conversation_id: str
    timestamp: datetime
```

## Storage Structure

### S3 Bucket Organization

```
retailiq-raw-data/
  {user_id}/
    {upload_timestamp}/
      sales_data.csv

retailiq-processed-data/
  {user_id}/
    sales_data.parquet
    forecasts/
      {product_id}/
        {forecast_date}.json
    anomalies/
      {detection_date}.json

retailiq-model-artifacts/
  {user_id}/
    prophet/
      {version}/
        model.pkl
        metrics.json
    xgboost/
      {version}/
        model.tar.gz
        metrics.json
    isolation-forest/
      {version}/
        model.pkl

retailiq-audit-logs/
  copilot-interactions/
    {user_id}/
      {date}/
        conversations.jsonl
```

### DynamoDB Tables

**Table: retailiq-metadata**
- Partition Key: `user_id` (String)
- Sort Key: `metadata_type#id` (String)
- Attributes: `data` (Map), `ttl` (Number), `created_at` (String), `updated_at` (String)
- GSI: `metadata_type-index` on `metadata_type`

**Table: retailiq-model-registry**
- Partition Key: `user_id` (String)
- Sort Key: `model_type#version` (String)
- Attributes: `model_uri` (String), `metrics` (Map), `status` (String), `deployed_at` (String)

**Table: retailiq-api-keys**
- Partition Key: `api_key_hash` (String)
- Attributes: `user_id` (String), `rate_limit` (Number), `created_at` (String), `expires_at` (String)


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property Reflection

After analyzing all acceptance criteria, I identified the following redundancies:
- Properties 5.2 and 5.3 (spike and drop detection) can be combined into a single comprehensive anomaly classification property
- Property 11.2 is redundant with Property 4.5 (regional filtering)
- Properties 3.2 and 3.3 can be combined into a single property about reorder point calculation and recommendation generation

### Data Validation Properties

**Property 1: CSV Schema Validation**

*For any* uploaded CSV file, if it contains all required columns (product_id, product_name, quantity, price, date, region) with correct data types, then validation should succeed; otherwise, validation should fail with a descriptive error message indicating the specific missing or invalid fields.

**Validates: Requirements 1.1, 1.3**

**Property 2: Date Parsing Consistency**

*For any* valid date string in supported formats (YYYY-MM-DD, DD/MM/YYYY, MM/DD/YYYY), parsing should succeed and produce the correct datetime value, and formatting that datetime back to a string should produce a valid date in one of the supported formats.

**Validates: Requirements 1.4**

**Property 3: Deduplication Idempotence**

*For any* sales dataset, adding duplicate records (same product_id and date) and then deduplicating should produce the same result as the original dataset without duplicates.

**Validates: Requirements 1.5**

### Forecasting Properties

**Property 4: Forecast Horizon Completeness**

*For any* valid forecast horizon (7, 14, or 30 days) and product with sufficient historical data, the generated forecast should contain exactly that many daily predictions, each with a date, predicted quantity, and confidence intervals.

**Validates: Requirements 2.1, 2.5**

**Property 5: Confidence Interval Ordering**

*For any* forecast prediction, the confidence intervals should satisfy: lower_bound_95 ≤ lower_bound ≤ predicted_quantity ≤ upper_bound ≤ upper_bound_95.

**Validates: Requirements 2.5**

### Inventory Optimization Properties

**Property 6: Stockout Risk Score Bounds**

*For any* product with current inventory and demand forecast, the calculated stockout risk score should be a numeric value between 0 and 100 (inclusive).

**Validates: Requirements 3.1**

**Property 7: Reorder Recommendation Generation**

*For any* product where current inventory level is below the calculated reorder point, a reorder recommendation should be generated with a positive recommended quantity that considers lead time, forecast demand, and safety stock.

**Validates: Requirements 3.2, 3.3, 3.4**

**Property 8: High-Priority Flagging**

*For any* product with a stockout risk score exceeding 70, the recommendation priority field should be set to 'high'.

**Validates: Requirements 3.5**

### Market Intelligence Properties

**Property 9: Top Products Ordering and Limit**

*For any* sales dataset and time period, the top N products by revenue should be correctly ordered (highest revenue first) and contain exactly N products (or fewer if the dataset has fewer than N products).

**Validates: Requirements 4.1**

**Property 10: Trend Classification Consistency**

*For any* product with at least 30 days of sales data, if the linear regression slope of daily sales is positive with p-value < 0.05, it should be classified as "trending up"; if negative with p-value < 0.05, it should be classified as "trending down"; otherwise, it should be classified as "stable".

**Validates: Requirements 4.2**

**Property 11: Category Aggregation Correctness**

*For any* sales dataset grouped by category, the sum of revenue across all categories should equal the total revenue of all individual sales records.

**Validates: Requirements 4.3**

**Property 12: Regional Filtering Completeness**

*For any* region filter applied to market intelligence queries, all returned data should only include sales records from that specific region, and no records from other regions should be present.

**Validates: Requirements 4.5, 11.2**

### Anomaly Detection Properties

**Property 13: Anomaly Classification**

*For any* detected anomaly, if the actual sales exceed mean + 2*std_dev, it should be classified as type 'spike'; if actual sales fall below mean - 2*std_dev, it should be classified as type 'drop'; and the anomaly object should include date, product_id, magnitude, and potential causes.

**Validates: Requirements 5.2, 5.3, 5.4**

**Property 14: Anomaly Grouping**

*For any* set of anomalies for the same product, those occurring within a 7-day window should be grouped into a single anomaly pattern, while anomalies more than 7 days apart should be in separate patterns.

**Validates: Requirements 5.5**

### AI Copilot Properties

**Property 15: Copilot Response Completeness**

*For any* copilot query that can be answered with available data, the response should include a non-empty answer text, a list of data sources used, and a confidence level (high, medium, or low).

**Validates: Requirements 6.4**

### ML Pipeline Properties

**Property 16: Training Trigger Threshold**

*For any* data upload, model retraining should be triggered if and only if the data volume has increased by more than 20% since the last training.

**Validates: Requirements 7.1**

**Property 17: Model Evaluation Completeness**

*For any* trained forecasting model, evaluation should produce a MAPE (Mean Absolute Percentage Error) metric value between 0 and 100.

**Validates: Requirements 7.3**

**Property 18: Model Deployment Condition**

*For any* newly trained model and currently deployed model, deployment should occur if and only if the new model's MAPE is strictly less than the current model's MAPE.

**Validates: Requirements 7.4**

### API Properties

**Property 19: API Authentication and Rate Limiting**

*For any* API request without a valid API key, the response should have HTTP status 401 (Unauthorized); and for any user exceeding 100 requests per minute, subsequent requests should return HTTP status 429 (Too Many Requests).

**Validates: Requirements 8.5**

**Property 20: API Response Status Codes**

*For any* API request, the response should use standard HTTP status codes: 200 for successful operations, 400 for invalid input, 404 for not found resources, and 500 for server errors.

**Validates: Requirements 8.6**

### Responsible AI Properties

**Property 21: Recommendation Explainability**

*For any* forecast or inventory recommendation, the response should include a non-empty explanation field describing the key factors that influenced the prediction.

**Validates: Requirements 9.1**

**Property 22: Forecast Metadata Completeness**

*For any* forecast result, it should include confidence level and historical accuracy metrics (MAPE) from the model's evaluation.

**Validates: Requirements 9.2**

**Property 23: Low Accuracy Warning**

*For any* forecast where the model's historical accuracy (MAPE) indicates less than 70% accuracy, a warning flag should be present in the response.

**Validates: Requirements 9.4**

**Property 24: Content Filtering**

*For any* copilot query containing inappropriate or harmful content (profanity, hate speech, personal attacks), the AI_Copilot should block the request and return an error message instead of processing it.

**Validates: Requirements 9.5**

### Localization Properties

**Property 25: Currency Formatting**

*For any* numeric currency value, when formatted for display, it should include the ₹ symbol, use Indian numbering system separators (commas for thousands, lakhs, crores), and display exactly 2 decimal places.

**Validates: Requirements 11.4**

### Security Properties

**Property 26: Data Isolation**

*For any* user querying sales data, forecasts, or recommendations, the system should only return data associated with that user's user_id, and no data from other users should be accessible.

**Validates: Requirements 12.3**

## Error Handling

### Validation Errors

**CSV Upload Errors**:
- Missing required columns → HTTP 400 with error: `"Missing required columns: [column_names]"`
- Invalid data types → HTTP 400 with error: `"Invalid data type in column [column_name]: expected [type], got [actual_type]"`
- Unparseable dates → HTTP 400 with error: `"Invalid date format in row [row_number]: [date_value]"`
- Negative quantities or prices → HTTP 400 with error: `"Invalid value in row [row_number]: [field] must be positive"`

**Forecast Request Errors**:
- Invalid horizon → HTTP 400 with error: `"Invalid forecast horizon: must be 7, 14, or 30 days"`
- Insufficient data → HTTP 200 with warning: `"Insufficient historical data (< 60 days). Using fallback method with reduced accuracy."`
- Product not found → HTTP 404 with error: `"Product [product_id] not found in sales data"`

**API Errors**:
- Missing API key → HTTP 401 with error: `"Authentication required: API key missing"`
- Invalid API key → HTTP 401 with error: `"Invalid API key"`
- Rate limit exceeded → HTTP 429 with error: `"Rate limit exceeded: 100 requests per minute"`
- Expired API key → HTTP 401 with error: `"API key expired"`

### ML Pipeline Errors

**Training Failures**:
- Insufficient data for training → Log to CloudWatch, send alert, skip training
- SageMaker training job failure → Log error, maintain current model, send alert
- Model evaluation failure → Log error, do not deploy new model, send alert

**Inference Errors**:
- SageMaker endpoint unavailable → Return HTTP 503 with error: `"Forecasting service temporarily unavailable"`
- Timeout during inference → Return HTTP 504 with error: `"Forecast request timed out"`
- Invalid input to model → Return HTTP 400 with error: `"Invalid input for forecasting model"`

### Bedrock LLM Errors

**Copilot Errors**:
- Bedrock API unavailable → Return error: `"AI Copilot temporarily unavailable. Please try again later."`
- Content filtered by guardrails → Return error: `"Your query contains inappropriate content and cannot be processed."`
- Query too long → Return error: `"Query exceeds maximum length of 2000 characters"`
- Ambiguous query → Return response: `"I need more information to answer your question. Could you please clarify [specific aspect]?"`

### Data Access Errors

**S3 Errors**:
- File not found → Return HTTP 404 with error: `"Data not found for user [user_id]"`
- Access denied → Return HTTP 403 with error: `"Access denied to requested resource"`
- S3 service error → Return HTTP 503 with error: `"Storage service temporarily unavailable"`

**DynamoDB Errors**:
- Item not found → Return HTTP 404 with error: `"Resource not found"`
- Throttling → Implement exponential backoff retry (3 attempts)
- Service error → Return HTTP 503 with error: `"Database service temporarily unavailable"`

### Error Recovery Strategies

1. **Retry Logic**: Implement exponential backoff for transient errors (network issues, throttling)
2. **Circuit Breaker**: After 5 consecutive failures to a service, open circuit for 60 seconds
3. **Fallback Methods**: Use simple moving average when Prophet/XGBoost fails
4. **Graceful Degradation**: Return cached results when real-time computation fails
5. **User Notification**: Always provide clear, actionable error messages to users

## Testing Strategy

### Dual Testing Approach

RetailIQ will use both unit testing and property-based testing to ensure comprehensive coverage:

- **Unit tests**: Verify specific examples, edge cases, error conditions, and integration points
- **Property tests**: Verify universal properties across all inputs using randomized test data

Both testing approaches are complementary and necessary. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across a wide range of inputs.

### Property-Based Testing Configuration

**Framework**: Use `hypothesis` for Python components (Lambda functions, data processing)

**Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `# Feature: retailiq, Property {number}: {property_text}`

**Example Property Test Structure**:
```python
from hypothesis import given, strategies as st
import hypothesis.strategies as st

@given(
    csv_data=st.lists(
        st.fixed_dictionaries({
            'product_id': st.text(min_size=1),
            'product_name': st.text(min_size=1),
            'quantity': st.integers(min_value=1),
            'price': st.floats(min_value=0.01),
            'date': st.dates(),
            'region': st.text(min_size=1)
        }),
        min_size=1
    )
)
@settings(max_examples=100)
def test_csv_validation_property(csv_data):
    """
    Feature: retailiq, Property 1: CSV Schema Validation
    For any uploaded CSV with required columns and correct types, validation succeeds.
    """
    # Test implementation
    pass
```

### Unit Testing Strategy

**Coverage Areas**:
1. **Data Validation**: Test specific CSV formats, edge cases (empty files, single row, large files)
2. **Date Parsing**: Test each supported date format individually
3. **Error Messages**: Verify exact error message content for known invalid inputs
4. **Integration Points**: Test Lambda function integration with S3, DynamoDB, SageMaker
5. **Edge Cases**: Empty datasets, single-product datasets, missing optional fields

**Test Organization**:
```
tests/
  unit/
    test_data_ingestion.py
    test_forecasting.py
    test_inventory_optimization.py
    test_market_intelligence.py
    test_anomaly_detection.py
    test_copilot.py
  property/
    test_data_validation_properties.py
    test_forecasting_properties.py
    test_inventory_properties.py
    test_market_intelligence_properties.py
    test_anomaly_properties.py
    test_api_properties.py
  integration/
    test_end_to_end_flows.py
    test_ml_pipeline.py
```

### Testing Priorities

**Critical Path (Must Test)**:
1. Data validation and ingestion (Properties 1-3)
2. Forecast generation and accuracy (Properties 4-5)
3. Inventory recommendations (Properties 6-8)
4. API authentication and security (Properties 19-20, 26)
5. Error handling for all services

**Important (Should Test)**:
1. Market intelligence calculations (Properties 9-12)
2. Anomaly detection (Properties 13-14)
3. ML pipeline automation (Properties 16-18)
4. Responsible AI features (Properties 21-24)

**Nice to Have (Can Test)**:
1. Currency formatting (Property 25)
2. Copilot response quality (Property 15)
3. Performance benchmarks

### Mock and Test Data Strategy

**Mocking**:
- Mock AWS services (S3, SageMaker, Bedrock, DynamoDB) using `moto` and `boto3` stubs
- Mock external dependencies (date/time for reproducibility)
- Use dependency injection for testability

**Test Data**:
- Generate synthetic sales data with known patterns (trends, seasonality, anomalies)
- Create fixture datasets for different scenarios:
  - Small retailer (100 products, 90 days history)
  - Medium retailer (1000 products, 180 days history)
  - Seasonal products (high variance)
  - Stable products (low variance)
- Include edge cases: single-day sales, zero sales periods, extreme values

### Continuous Testing

**CI/CD Integration**:
- Run all unit tests on every commit
- Run property tests on pull requests
- Run integration tests before deployment
- Automated test reporting with coverage metrics (target: 80% code coverage)

**Monitoring in Production**:
- Track forecast accuracy (MAPE) over time
- Monitor API error rates and response times
- Alert on anomaly detection failures
- Log all AI-generated responses for quality review
