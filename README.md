# Multi-Platform Content Aggregator & Social Hub
## Project Overview

### Vision Statement
Build a unified platform that aggregates content from multiple sources (Reddit, YouTube, GitHub, News APIs) allowing users to create personalized feeds, discover content across platforms, and engage socially around shared interests.

### Target Users
- Developers who want to stay updated with tech trends across platforms
- Content creators looking for inspiration and trending topics
- Tech enthusiasts who consume content from multiple sources daily
- Teams wanting to share and discuss relevant content

---

## User Experience

### Core Features
1. **Unified Content Feed** - Single interface showing content from all platforms
2. **Custom Feed Creation** - Users create personalized content streams
3. **Cross-Platform Search** - Search simultaneously across all integrated platforms
4. **Social Engagement** - Comment, like, share, and follow within the platform
5. **Content Collections** - Save and organize content into shareable collections
6. **Real-time Updates** - Live notifications for new content matching user interests

### User Journey Example
```
1. User signs up with email/Google
2. Sees default "Trending Tech" feed with mixed content:
   - GitHub: "awesome-microservices" repo (1.2k stars)
   - YouTube: "System Design Interview" video (45 min)
   - Reddit: "Best practices for APIs" discussion (156 comments)
   - News: "Docker announces new features" article
3. Creates custom feed: "Backend Development Learning"
4. Sets filters: Java, Spring Boot, Microservices
5. Saves interesting content to "Weekly Learning" collection
6. Shares collection with team members
```

---

## Technical Architecture

### Microservices Structure

#### 1. **API Gateway Service**
- **Technology**: Spring Cloud Gateway
- **Responsibilities**:
  - Route requests to appropriate microservices
  - Rate limiting and throttling
  - Authentication validation
  - Load balancing
- **Port**: 8080

#### 2. **User Management Service**
- **Technology**: Spring Boot + PostgreSQL
- **Responsibilities**:
  - User registration/authentication
  - Profile management
  - External account linking (optional GitHub/Reddit/YouTube)
  - JWT token generation
- **Port**: 8081
- **Database**: users_db

#### 3. **Content Ingestion Service**
- **Technology**: Spring Boot + Kafka
- **Responsibilities**:
  - Fetch content from external APIs (Reddit, YouTube, GitHub, NewsAPI)
  - Handle API rate limiting and quotas
  - Schedule periodic content fetching
  - Publish ingested content to message queue
- **Port**: 8082
- **External APIs**:
  - Reddit API (OAuth 2.0)
  - YouTube Data API v3
  - GitHub REST API
  - NewsAPI

#### 4. **Content Processing Service**
- **Technology**: Spring Boot + Elasticsearch
- **Responsibilities**:
  - Normalize content from different sources
  - Extract and tag content categories
  - Remove duplicates
  - Index content for search
  - Content enrichment (metadata extraction)
- **Port**: 8083
- **Database**: Elasticsearch cluster

#### 5. **Feed Management Service**
- **Technology**: Spring Boot + Redis + PostgreSQL
- **Responsibilities**:
  - Create and manage user custom feeds
  - Apply filters and preferences
  - Generate personalized content recommendations
  - Cache popular feeds
- **Port**: 8084
- **Databases**: feeds_db + Redis cache

#### 6. **Social Features Service**
- **Technology**: Spring Boot + PostgreSQL
- **Responsibilities**:
  - Comments and reactions system
  - User following/followers
  - Content sharing and collections
  - Activity feed generation
- **Port**: 8085
- **Database**: social_db

#### 7. **Search Service**
- **Technology**: Spring Boot + Elasticsearch
- **Responsibilities**:
  - Cross-platform content search
  - Advanced filtering and sorting
  - Search suggestions and autocomplete
  - Search analytics
- **Port**: 8086

#### 8. **Notification Service**
- **Technology**: Spring Boot + WebSocket + RabbitMQ
- **Responsibilities**:
  - Real-time notifications via WebSocket
  - Email notifications
  - Push notifications to mobile (future)
  - Notification preferences management
- **Port**: 8087

#### 9. **Analytics Service**
- **Technology**: Spring Boot + InfluxDB
- **Responsibilities**:
  - User engagement tracking
  - Popular content identification
  - Platform usage statistics
  - Performance metrics
- **Port**: 8088

---

## Technology Stack

### Backend Framework
- **Spring Boot 3.x** - Main framework
- **Spring Cloud** - Microservices infrastructure
- **Spring Security** - Authentication and authorization
- **Spring Data JPA** - Database interactions

### Databases
- **PostgreSQL** - Primary relational database
- **Redis** - Caching and session management
- **Elasticsearch** - Search and content indexing
- **InfluxDB** - Time-series data for analytics

### Message Queue & Streaming
- **Apache Kafka** - Event streaming for content ingestion
- **RabbitMQ** - Task queues and notifications

### Service Discovery & Monitoring
- **Eureka Server** - Service discovery
- **Zipkin** - Distributed tracing
- **Spring Boot Actuator** - Health monitoring

### External APIs
- **Reddit API** - Posts, comments, subreddits
- **YouTube Data API v3** - Video metadata, channels
- **GitHub REST API** - Repositories, trends, issues
- **NewsAPI** - News articles from multiple sources

---

## Database Schema Design

### User Management Service (PostgreSQL)
```sql
-- Users table
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT true
);

-- External account connections
CREATE TABLE user_external_accounts (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id),
    platform VARCHAR(50) NOT NULL, -- 'github', 'reddit', 'youtube'
    external_user_id VARCHAR(255),
    access_token TEXT,
    refresh_token TEXT,
    expires_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Content Processing (Elasticsearch)
```json
{
  "content_index": {
    "mappings": {
      "properties": {
        "id": {"type": "keyword"},
        "platform": {"type": "keyword"},
        "title": {"type": "text"},
        "description": {"type": "text"},
        "url": {"type": "keyword"},
        "author": {"type": "keyword"},
        "created_at": {"type": "date"},
        "tags": {"type": "keyword"},
        "category": {"type": "keyword"},
        "engagement_score": {"type": "integer"},
        "platform_specific_data": {"type": "object"}
      }
    }
  }
}
```

### Feed Management (PostgreSQL)
```sql
-- Custom feeds
CREATE TABLE user_feeds (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    filters JSONB, -- Store filter criteria
    is_public BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- User content interactions
CREATE TABLE user_content_interactions (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id),
    content_id VARCHAR(255) NOT NULL,
    interaction_type VARCHAR(50), -- 'like', 'save', 'share'
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, content_id, interaction_type)
);
```

### Social Features (PostgreSQL)
```sql
-- Comments
CREATE TABLE comments (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id),
    content_id VARCHAR(255) NOT NULL,
    parent_comment_id BIGINT REFERENCES comments(id),
    comment_text TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- User follows
CREATE TABLE user_follows (
    id BIGSERIAL PRIMARY KEY,
    follower_id BIGINT REFERENCES users(id),
    following_id BIGINT REFERENCES users(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(follower_id, following_id)
);

-- Collections
CREATE TABLE collections (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    is_public BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE collection_items (
    id BIGSERIAL PRIMARY KEY,
    collection_id BIGINT REFERENCES collections(id),
    content_id VARCHAR(255) NOT NULL,
    added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## API Specifications

### **User Management Service** (Port 8081)
```
POST /api/auth/register
POST /api/auth/login
POST /api/auth/refresh
POST /api/auth/logout
GET  /api/auth/profile
PUT  /api/auth/profile
POST /api/auth/connect/{platform} (GitHub, Reddit, YouTube)
DELETE /api/auth/disconnect/{platform}
GET  /api/auth/connected-accounts
```

### **Content Ingestion Service** (Port 8082) - Internal/Admin Only
```
POST /api/admin/ingestion/trigger/{platform}
GET  /api/admin/ingestion/status
GET  /api/admin/ingestion/health
PUT  /api/admin/ingestion/schedule/{platform}
GET  /api/admin/ingestion/stats
```

### **Content Processing Service** (Port 8083) - Internal Only
```
GET  /api/internal/content/processed/{contentId}
POST /api/internal/content/reprocess/{contentId}
GET  /api/internal/content/health
```

### **Feed Management Service** (Port 8084)
```
GET    /api/feeds/user/{userId}
POST   /api/feeds
PUT    /api/feeds/{feedId}
DELETE /api/feeds/{feedId}
GET    /api/feeds/{feedId}/content?page={page}&size={size}
POST   /api/feeds/{feedId}/subscribe
DELETE /api/feeds/{feedId}/unsubscribe
GET    /api/feeds/public/trending
GET    /api/feeds/recommendations
```

### **Search Service** (Port 8086)
```
GET  /api/search?q={query}&platforms={platforms}&filters={filters}
GET  /api/search/suggestions?q={partial_query}
GET  /api/search/trending-queries
POST /api/search/save-search
GET  /api/search/saved-searches
GET  /api/search/filters/available
```

### **Social Features Service** (Port 8085)
```
# Comments
POST   /api/social/comments
GET    /api/social/comments/content/{contentId}
PUT    /api/social/comments/{commentId}
DELETE /api/social/comments/{commentId}
POST   /api/social/comments/{commentId}/like
DELETE /api/social/comments/{commentId}/unlike

# Following
POST   /api/social/follow/{userId}
DELETE /api/social/unfollow/{userId}
GET    /api/social/followers/{userId}
GET    /api/social/following/{userId}
GET    /api/social/follow-suggestions

# Collections
GET    /api/social/collections/user/{userId}
POST   /api/social/collections
PUT    /api/social/collections/{collectionId}
DELETE /api/social/collections/{collectionId}
POST   /api/social/collections/{collectionId}/items
DELETE /api/social/collections/{collectionId}/items/{itemId}
GET    /api/social/collections/{collectionId}/items
POST   /api/social/collections/{collectionId}/share

# Content Interactions
POST   /api/social/content/{contentId}/like
DELETE /api/social/content/{contentId}/unlike
POST   /api/social/content/{contentId}/save
DELETE /api/social/content/{contentId}/unsave
POST   /api/social/content/{contentId}/share
GET    /api/social/content/{contentId}/stats
```

### **Notification Service** (Port 8087)
```
# WebSocket Endpoint
WS   /api/notifications/ws

# REST Endpoints
GET  /api/notifications/user/{userId}
PUT  /api/notifications/{notificationId}/read
PUT  /api/notifications/mark-all-read
GET  /api/notifications/preferences
PUT  /api/notifications/preferences
POST /api/notifications/test/{userId}
GET  /api/notifications/history
```

### **Analytics Service** (Port 8088)
```
# Public Analytics
GET  /api/analytics/trending/content
GET  /api/analytics/trending/platforms
GET  /api/analytics/popular/tags

# User Analytics (Personal Dashboard)
GET  /api/analytics/user/{userId}/activity
GET  /api/analytics/user/{userId}/interests
GET  /api/analytics/user/{userId}/reading-time

# Admin Analytics
GET  /api/admin/analytics/user-engagement
GET  /api/admin/analytics/platform-performance
GET  /api/admin/analytics/content-metrics
GET  /api/admin/analytics/system-health
```

### **Content Gateway Endpoints** (Via API Gateway - Port 8080)
```
# Unified Content Access
GET  /api/content/feed/{feedId}
GET  /api/content/trending
GET  /api/content/{contentId}
GET  /api/content/discover
GET  /api/content/categories
```

---

## Service Communication Patterns

### **Direct API Calls (Synchronous)**
```
API Gateway → All Services (routing requests)
Feed Management → Search Service (query content)
Social Features → User Management (validate users)  
Notification Service → User Management (get user preferences)
```

### **Event-Driven Communication (Asynchronous)**
```
Content Ingestion → Kafka → Content Processing
Content Processing → Kafka → Feed Management
User Activity → RabbitMQ → Analytics Service
System Events → RabbitMQ → Notification Service
```

### **Internal-Only Services**
- **Content Ingestion**: Only has admin endpoints for monitoring/control
- **Content Processing**: Internal service, no direct user access
- **Analytics**: Mostly internal data collection, some read endpoints

### **Public-Facing Services**
- **User Management**: Authentication and profile management
- **Feed Management**: Core user feature - custom feeds
- **Search Service**: Content discovery across platforms
- **Social Features**: Comments, follows, collections
- **Notification Service**: Real-time updates to users

---

## Event-Driven Architecture

### Kafka Topics
```
content-ingestion-topic:
- New content fetched from external APIs
- Partition by platform for parallel processing

content-processed-topic:
- Content after normalization and enrichment
- Ready for indexing and feed generation

user-activity-topic:
- User interactions (likes, saves, comments)
- Used for analytics and recommendation updates

notification-topic:
- Events that trigger notifications
- New content matching user interests
```

### Event Flow Example
```
1. Content Ingestion Service fetches Reddit posts
2. Publishes to 'content-ingestion-topic'
3. Content Processing Service consumes, normalizes content
4. Publishes to 'content-processed-topic'
5. Feed Management Service updates relevant user feeds
6. Notification Service sends real-time updates to interested users
```

---

## Security Implementation

### Authentication Strategy
- **JWT Tokens** for stateless authentication
- **Refresh Token** rotation for security
- **OAuth 2.0** for external platform integration
- **Rate Limiting** per user and IP

### API Security
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
            .csrf().disable()
            .sessionManagement().sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers("/api/content/trending").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2.jwt())
            .build();
    }
}
```

### External API Security
- Store API keys in environment variables
- Implement circuit breaker for external API failures
- Rate limiting to respect external API quotas

---

## Development Setup

### Prerequisites
- Java 17+
- Docker & Docker Compose
- Maven 3.8+
- PostgreSQL 14+
- Redis 6+
- Elasticsearch 8+

### Local Development Environment
```yaml
# docker-compose.yml
version: '3.8'
services:
  postgres:
    image: postgres:14
    environment:
      POSTGRES_DB: content_aggregator
      POSTGRES_USER: dev
      POSTGRES_PASSWORD: dev123
    ports:
      - "5432:5432"
      
  redis:
    image: redis:6-alpine
    ports:
      - "6379:6379"
      
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.5.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
    ports:
      - "9200:9200"
      
  kafka:
    image: confluentinc/cp-kafka:latest
    environment:
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
    ports:
      - "9092:9092"
    depends_on:
      - zookeeper
      
  zookeeper:
    image: confluentinc/cp-zookeeper:latest
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000
    ports:
      - "2181:2181"
```

### Environment Configuration
```properties
# application-dev.yml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/content_aggregator
    username: dev
    password: dev123
  redis:
    host: localhost
    port: 6379
  kafka:
    bootstrap-servers: localhost:9092

# External API Configuration
external-apis:
  reddit:
    client-id: ${REDDIT_CLIENT_ID}
    client-secret: ${REDDIT_CLIENT_SECRET}
  youtube:
    api-key: ${YOUTUBE_API_KEY}
  github:
    token: ${GITHUB_TOKEN}
  news:
    api-key: ${NEWS_API_KEY}
```

---

## Development Workflow

### Team Structure
**4 Team Members - Recommended Service Assignment:**
- **Member 1**: API Gateway + User Management Service
- **Member 2**: Content Ingestion + Content Processing Services  
- **Member 3**: Feed Management + Search Services
- **Member 4**: Social Features + Notification Services

### Development Phases

#### Phase 1: Foundation (Week 1-2)
- Set up project structure and shared dependencies
- Implement API Gateway with basic routing
- Create User Management Service with JWT authentication
- Set up databases and Docker environment

#### Phase 2: Content Pipeline (Week 3-4)
- Implement Content Ingestion Service
- Integrate with external APIs (Reddit, YouTube, GitHub, NewsAPI)
- Build Content Processing Service with Elasticsearch
- Set up Kafka for event streaming

#### Phase 3: Core Features (Week 5-6)
- Develop Feed Management Service
- Implement basic Search functionality
- Create Social Features (comments, likes, follows)
- Build Notification Service with WebSocket

#### Phase 4: Enhancement (Week 7-8)
- Add Analytics Service
- Implement advanced search features
- Optimize performance and caching
- Add comprehensive testing

### Git Workflow
```
main branch: Production-ready code
develop branch: Integration branch
feature branches: feature/service-name-feature-description

Example:
feature/user-management-jwt-auth
feature/content-ingestion-reddit-api
feature/feed-management-custom-feeds
```

### Testing Strategy
- **Unit Tests**: Each service with 80%+ coverage
- **Integration Tests**: Database and external API interactions
- **Contract Tests**: Service-to-service communication
- **End-to-End Tests**: Critical user journeys

---

## API Keys and External Services Setup

### Required API Keys
1. **Reddit API**
   - Create app at: https://www.reddit.com/prefs/apps
   - Get: client_id, client_secret
   - Rate limit: 60 requests/minute

2. **YouTube Data API**
   - Enable at: Google Cloud Console
   - Get: API key
   - Quota: 10,000 units/day (free tier)

3. **GitHub API**
   - Personal access token: https://github.com/settings/tokens
   - Rate limit: 5,000 requests/hour (authenticated)

4. **NewsAPI**
   - Register at: https://newsapi.org/
   - Get: API key
   - Free tier: 1,000 requests/day

### Environment Variables Setup
```bash
# .env file
REDDIT_CLIENT_ID=your_reddit_client_id
REDDIT_CLIENT_SECRET=your_reddit_client_secret
YOUTUBE_API_KEY=your_youtube_api_key
GITHUB_TOKEN=your_github_token
NEWS_API_KEY=your_news_api_key

JWT_SECRET=your_jwt_secret_key
DATABASE_URL=jdbc:postgresql://localhost:5432/content_aggregator
REDIS_URL=redis://localhost:6379
ELASTICSEARCH_URL=http://localhost:9200
```

---

## Monitoring and Observability

### Health Checks
```java
@Component
public class ExternalApiHealthIndicator implements HealthIndicator {
    @Override
    public Health health() {
        // Check external API connectivity
        return Health.up()
            .withDetail("reddit-api", checkRedditApi())
            .withDetail("youtube-api", checkYouTubeApi())
            .build();
    }
}
```

### Metrics to Track
- API response times
- External API quota usage
- User engagement rates
- Content ingestion success rates
- Search query performance

### Logging Strategy
```java
// Structured logging with correlation IDs
@Slf4j
@Component  
public class ContentIngestionService {
    
    public void ingestContent(String platform) {
        MDC.put("correlationId", UUID.randomUUID().toString());
        MDC.put("platform", platform);
        
        log.info("Starting content ingestion for platform: {}", platform);
        // ... ingestion logic
        log.info("Content ingestion completed. Items processed: {}", count);
        
        MDC.clear();
    }
}
```

---

## Performance Considerations

### Caching Strategy
- **Redis Cache**: User sessions, popular feeds, trending content
- **Application Cache**: External API responses (with TTL)
- **Database Indexing**: Optimized queries for search and feeds

### Rate Limiting
```java
@Component
public class RateLimitingService {
    
    @RateLimiter(name = "reddit-api", fallbackMethod = "fallbackMethod")
    public CompletableFuture<List<RedditPost>> fetchRedditPosts() {
        // API call implementation
    }
    
    public CompletableFuture<List<RedditPost>> fallbackMethod(Exception ex) {
        return CompletableFuture.completedFuture(getCachedPosts());
    }
}
```

### Scalability Considerations
- Horizontal scaling for stateless services
- Database read replicas for search-heavy operations
- Message queue partitioning for parallel processing
- CDN for static content delivery

---

## Deployment Strategy

### Docker Configuration
```dockerfile
# Dockerfile for microservices
FROM openjdk:17-jdk-slim
COPY target/content-aggregator-*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

### Production Environment
- **Container Orchestration**: Kubernetes or Docker Swarm
- **Load Balancing**: Nginx or cloud load balancer
- **Database**: Managed PostgreSQL (AWS RDS, Google Cloud SQL)
- **Monitoring**: Prometheus + Grafana
- **Logging**: ELK Stack (Elasticsearch, Logstash, Kibana)

---

## Future Enhancements

### Phase 2 Features
- Mobile app with push notifications
- Machine learning content recommendations
- Integration with more platforms (Twitter, LinkedIn, Medium)
- Advanced analytics dashboard
- Content scheduling and automation
- Team collaboration features

### Technical Improvements
- GraphQL API for flexible data fetching
- Microservices mesh with Istio
- Event sourcing for audit trails
- CQRS pattern implementation
- Multi-region deployment

---

## Getting Started Checklist

### Team Setup
- [ ] Clone repository and set up development environment
- [ ] Set up Docker containers for local development
- [ ] Obtain and configure all external API keys
- [ ] Create shared Slack/Discord channel for communication
- [ ] Set up project management tool (Jira, Trello, GitHub Projects)

### Week 1 Goals
- [ ] Complete project setup and environment configuration
- [ ] Implement basic API Gateway with routing
- [ ] Create User Management Service with registration/login
- [ ] Set up CI/CD pipeline with basic tests
- [ ] Document API contracts and database schemas

### Success Metrics
- All microservices running and communicating
- Content successfully aggregated from at least 2 platforms
- Users can create accounts and custom feeds
- Real-time notifications working
- Comprehensive test coverage (>80%)

---

## Resources and References

### Learning Materials
- [Spring Cloud Documentation](https://spring.io/projects/spring-cloud)
- [Kafka Documentation](https://kafka.apache.org/documentation/)
- [Elasticsearch Guide](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
- [Microservices Patterns](https://microservices.io/patterns/)

### API Documentation
- [Reddit API](https://www.reddit.com/dev/api/)
- [YouTube Data API](https://developers.google.com/youtube/v3)
- [GitHub REST API](https://docs.github.com/en/rest)
- [NewsAPI](https://newsapi.org/docs)

### Tools and Libraries
- [Spring Boot Starter](https://start.spring.io/)
- [Testcontainers](https://www.testcontainers.org/) for integration testing
- [OpenAPI/Swagger](https://springdoc.org/) for API documentation
- [Docker Compose](https://docs.docker.com/compose/) for local development

---

## Contact and Support

### Team Communication
- **Daily Standups**: 9:00 AM (discuss progress, blockers, plans)
- **Code Reviews**: All PRs require at least one approval
- **Weekly Retrospectives**: Discuss what's working and what needs improvement

### Technical Support
- **Architecture Questions**: Team lead or senior developer
- **External API Issues**: Check API status pages and documentation
- **Infrastructure Problems**: DevOps team or cloud provider support

---

*This documentation will be updated as the project evolves. All team members should contribute to keeping it current and comprehensive.*
