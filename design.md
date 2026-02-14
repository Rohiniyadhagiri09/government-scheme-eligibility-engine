# Design Document: Government Scheme Eligibility & Guidance Engine

## Overview

The Government Scheme Eligibility & Guidance Engine is a mobile-first application designed to democratize access to government welfare schemes for underserved populations in India. The system addresses the critical gap between scheme availability and citizen awareness by providing personalized eligibility matching, simplified explanations, and actionable guidance in local languages.

The architecture follows a modular, layered approach optimized for low-end devices and poor network conditions. The core matching engine uses a rule-based system that evaluates user profiles against scheme eligibility criteria, while the presentation layer adapts content for different literacy levels and language preferences. The system is designed for horizontal scalability to support millions of users and vertical extensibility to accommodate new user categories and schemes.

Key design principles:
- **Simplicity First**: UI and interactions optimized for users with limited digital literacy
- **Offline-First**: Core functionality available without constant connectivity
- **Performance**: Fast response times even on 2G networks and low-end devices
- **Modularity**: Easy to extend with new schemes, languages, and user categories
- **Privacy**: User data encrypted and anonymized with minimal retention

## Architecture

The system follows a three-tier architecture with clear separation between presentation, business logic, and data layers:

```
┌─────────────────────────────────────────────────────────┐
│                  Presentation Layer                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   Mobile UI  │  │ Voice Interface│ │  Language    │  │
│  │   (React)    │  │   (Web Speech) │ │  Adapter     │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                   Business Logic Layer                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  Eligibility │  │  Explanation │  │  Application │  │
│  │    Engine    │  │  Generator   │  │    Guide     │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│  ┌──────────────┐  ┌──────────────┐                    │
│  │   Profile    │  │   Matching   │                    │
│  │  Validator   │  │   Ranker     │                    │
│  └──────────────┘  └──────────────┘                    │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                      Data Layer                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   Scheme     │  │    User      │  │    Cache     │  │
│  │  Repository  │  │  Repository  │  │   Manager    │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### Component Responsibilities

**Presentation Layer:**
- Mobile UI: Renders forms, results, and guidance with accessibility features
- Voice Interface: Handles speech-to-text and text-to-speech for low-literacy users
- Language Adapter: Translates content between English and regional languages

**Business Logic Layer:**
- Eligibility Engine: Core matching logic that evaluates profiles against scheme rules
- Explanation Generator: Converts policy language into simple, conversational text
- Application Guide: Generates step-by-step instructions for scheme applications
- Profile Validator: Ensures user profile data meets quality and format requirements
- Matching Ranker: Sorts eligible schemes by relevance and benefit value

**Data Layer:**
- Scheme Repository: Manages CRUD operations for government schemes
- User Repository: Handles user profile storage with encryption
- Cache Manager: Implements offline-first caching strategy

## Components and Interfaces

### 1. User Profile Component

**Purpose**: Collects, validates, and stores user demographic and socioeconomic information.

**Data Structure**:
```typescript
interface UserProfile {
  userId: string;
  age: number;
  gender: 'male' | 'female' | 'other';
  incomeLevel: number; // Annual income in INR
  educationLevel: 'no_formal' | 'primary' | 'secondary' | 'higher_secondary' | 'graduate' | 'postgraduate';
  occupation: string;
  state: string;
  district: string;
  category: 'general' | 'obc' | 'sc' | 'st' | 'ews';
  maritalStatus?: 'single' | 'married' | 'widowed' | 'divorced';
  hasDisability?: boolean;
  createdAt: Date;
  updatedAt: Date;
}
```

**Interface**:
```typescript
interface ProfileValidator {
  validateProfile(profile: UserProfile): ValidationResult;
  validateAge(age: number): boolean;
  validateIncome(income: number): boolean;
  isComplete(profile: UserProfile): boolean;
}

interface ValidationResult {
  isValid: boolean;
  errors: ValidationError[];
}

interface ValidationError {
  field: string;
  message: string;
}
```

### 2. Scheme Database Component

**Purpose**: Stores and manages government scheme information with eligibility rules.

**Data Structure**:
```typescript
interface Scheme {
  schemeId: string;
  name: string;
  description: string;
  benefits: string;
  benefitAmount?: number;
  eligibilityRules: EligibilityRule[];
  requiredDocuments: Document[];
  applicationProcess: ApplicationStep[];
  applicationDeadline?: Date;
  targetAudience: string[];
  state?: string; // null for central schemes
  isActive: boolean;
  commonRejectionReasons: string[];
  officialUrl?: string;
  createdAt: Date;
  updatedAt: Date;
}

interface EligibilityRule {
  ruleId: string;
  field: keyof UserProfile;
  operator: 'equals' | 'greaterThan' | 'lessThan' | 'greaterThanOrEqual' | 'lessThanOrEqual' | 'in' | 'notIn';
  value: any;
  logicalOperator?: 'AND' | 'OR';
}

interface Document {
  documentId: string;
  name: string;
  description: string;
  isMandatory: boolean;
}

interface ApplicationStep {
  stepNumber: number;
  instruction: string;
  details?: string;
}
```

**Interface**:
```typescript
interface SchemeRepository {
  getAllActiveSchemes(): Promise<Scheme[]>;
  getSchemeById(schemeId: string): Promise<Scheme | null>;
  getSchemesByState(state: string): Promise<Scheme[]>;
  addScheme(scheme: Scheme): Promise<void>;
  updateScheme(schemeId: string, updates: Partial<Scheme>): Promise<void>;
  deactivateScheme(schemeId: string): Promise<void>;
}
```

### 3. Eligibility Engine Component

**Purpose**: Core matching logic that determines which schemes a user qualifies for.

**Interface**:
```typescript
interface EligibilityEngine {
  evaluateEligibility(profile: UserProfile, schemes: Scheme[]): MatchingResult[];
  checkSingleScheme(profile: UserProfile, scheme: Scheme): boolean;
  evaluateRule(profile: UserProfile, rule: EligibilityRule): boolean;
}

interface MatchingResult {
  scheme: Scheme;
  isEligible: boolean;
  matchedRules: EligibilityRule[];
  eligibilityExplanation: string;
  relevanceScore: number;
}
```

**Algorithm**:
The eligibility engine evaluates each scheme's rules against the user profile:
1. For each scheme, iterate through all eligibility rules
2. Evaluate each rule based on its operator and the corresponding profile field value
3. Combine rule results using logical operators (AND/OR)
4. If all rules pass, mark the scheme as eligible
5. Generate explanation by listing which profile attributes satisfied which rules
6. Calculate relevance score based on benefit amount and deadline proximity

### 4. Explanation Generator Component

**Purpose**: Converts technical policy language into simple, conversational explanations.

**Interface**:
```typescript
interface ExplanationGenerator {
  simplifySchemeDescription(scheme: Scheme, languageCode: string): string;
  generateEligibilityExplanation(profile: UserProfile, matchedRules: EligibilityRule[]): string;
  translateContent(text: string, targetLanguage: string): Promise<string>;
}
```

**Simplification Strategy**:
- Replace jargon with common words (e.g., "beneficiary" → "person who gets help")
- Break long sentences into short, clear statements
- Use active voice and direct language
- Add context for technical terms when unavoidable
- Structure information with clear headings and bullet points

### 5. Application Guide Component

**Purpose**: Generates step-by-step instructions for applying to schemes.

**Interface**:
```typescript
interface ApplicationGuideGenerator {
  generateGuide(scheme: Scheme): ApplicationGuide;
  formatDocumentList(documents: Document[]): string;
  highlightDeadlines(scheme: Scheme): string | null;
}

interface ApplicationGuide {
  schemeId: string;
  steps: ApplicationStep[];
  requiredDocuments: Document[];
  submissionMethod: 'online' | 'offline' | 'both';
  submissionDetails: string;
  estimatedProcessingTime?: string;
  deadline?: Date;
  commonMistakes: string[];
}
```

### 6. Voice Interface Component

**Purpose**: Enables voice-based interaction for low-literacy users.

**Interface**:
```typescript
interface VoiceInterface {
  startListening(languageCode: string): void;
  stopListening(): void;
  speak(text: string, languageCode: string): Promise<void>;
  onSpeechRecognized(callback: (text: string) => void): void;
  onSpeechError(callback: (error: Error) => void): void;
}
```

**Implementation Notes**:
- Use Web Speech API for browser-based voice recognition
- Implement fallback to server-side speech recognition for unsupported browsers
- Optimize audio compression for low-bandwidth transmission
- Support regional language voice models

### 7. Language Adapter Component

**Purpose**: Handles translation and localization for regional languages.

**Interface**:
```typescript
interface LanguageAdapter {
  translate(text: string, targetLanguage: string): Promise<string>;
  getAvailableLanguages(): string[];
  setUserLanguage(userId: string, languageCode: string): Promise<void>;
  getUserLanguage(userId: string): Promise<string>;
}

type SupportedLanguage = 'en' | 'hi' | 'ta' | 'te' | 'bn' | 'mr';
```

**Translation Strategy**:
- Pre-translate static content (UI labels, common phrases) and store in resource files
- Use translation API for dynamic content (scheme descriptions, user-generated text)
- Cache translations to minimize API calls and support offline mode
- Maintain glossary of scheme-specific terms for consistent translation

### 8. Cache Manager Component

**Purpose**: Implements offline-first caching for poor connectivity scenarios.

**Interface**:
```typescript
interface CacheManager {
  cacheSchemes(schemes: Scheme[]): Promise<void>;
  getCachedSchemes(): Promise<Scheme[]>;
  cacheUserProfile(profile: UserProfile): Promise<void>;
  getCachedProfile(userId: string): Promise<UserProfile | null>;
  isCacheStale(): boolean;
  syncWithServer(): Promise<void>;
  clearCache(): Promise<void>;
}
```

**Caching Strategy**:
- Cache top 50 most relevant schemes based on user profile
- Store scheme data in IndexedDB for persistent offline access
- Implement cache invalidation based on time (24-hour TTL)
- Sync cache in background when connectivity improves
- Display staleness indicator when showing cached data

### 9. Matching Ranker Component

**Purpose**: Sorts eligible schemes by relevance to maximize user benefit.

**Interface**:
```typescript
interface MatchingRanker {
  rankMatches(matches: MatchingResult[], profile: UserProfile): MatchingResult[];
  calculateRelevanceScore(match: MatchingResult, profile: UserProfile): number;
}
```

**Ranking Algorithm**:
```
relevanceScore = (benefitWeight * normalizedBenefit) + 
                 (urgencyWeight * urgencyScore) + 
                 (targetWeight * targetAudienceMatch)

where:
- normalizedBenefit = benefitAmount / maxBenefitAmount (0-1 scale)
- urgencyScore = 1 - (daysUntilDeadline / 365) (higher for approaching deadlines)
- targetAudienceMatch = 1 if profile matches target audience, 0.5 otherwise
- benefitWeight = 0.5, urgencyWeight = 0.3, targetWeight = 0.2
```

## Data Models

### Database Schema

**Users Table**:
```sql
CREATE TABLE users (
  user_id UUID PRIMARY KEY,
  age INTEGER NOT NULL CHECK (age >= 0 AND age <= 120),
  gender VARCHAR(10) NOT NULL,
  income_level DECIMAL(12, 2) NOT NULL CHECK (income_level >= 0),
  education_level VARCHAR(20) NOT NULL,
  occupation VARCHAR(100),
  state VARCHAR(50) NOT NULL,
  district VARCHAR(50) NOT NULL,
  category VARCHAR(10),
  marital_status VARCHAR(20),
  has_disability BOOLEAN DEFAULT FALSE,
  preferred_language VARCHAR(5) DEFAULT 'en',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  encrypted_data BYTEA -- Encrypted sensitive fields
);

CREATE INDEX idx_users_state_district ON users(state, district);
CREATE INDEX idx_users_income ON users(income_level);
```

**Schemes Table**:
```sql
CREATE TABLE schemes (
  scheme_id UUID PRIMARY KEY,
  name VARCHAR(200) NOT NULL,
  description TEXT NOT NULL,
  benefits TEXT NOT NULL,
  benefit_amount DECIMAL(12, 2),
  target_audience TEXT[],
  state VARCHAR(50), -- NULL for central schemes
  is_active BOOLEAN DEFAULT TRUE,
  official_url TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_schemes_state ON schemes(state);
CREATE INDEX idx_schemes_active ON schemes(is_active);
```

**Eligibility Rules Table**:
```sql
CREATE TABLE eligibility_rules (
  rule_id UUID PRIMARY KEY,
  scheme_id UUID REFERENCES schemes(scheme_id) ON DELETE CASCADE,
  field VARCHAR(50) NOT NULL,
  operator VARCHAR(20) NOT NULL,
  value JSONB NOT NULL,
  logical_operator VARCHAR(3) DEFAULT 'AND',
  rule_order INTEGER NOT NULL
);

CREATE INDEX idx_rules_scheme ON eligibility_rules(scheme_id);
```

**Documents Table**:
```sql
CREATE TABLE required_documents (
  document_id UUID PRIMARY KEY,
  scheme_id UUID REFERENCES schemes(scheme_id) ON DELETE CASCADE,
  name VARCHAR(200) NOT NULL,
  description TEXT,
  is_mandatory BOOLEAN DEFAULT TRUE
);
```

**Application Steps Table**:
```sql
CREATE TABLE application_steps (
  step_id UUID PRIMARY KEY,
  scheme_id UUID REFERENCES schemes(scheme_id) ON DELETE CASCADE,
  step_number INTEGER NOT NULL,
  instruction TEXT NOT NULL,
  details TEXT
);
```

**User Sessions Table** (for analytics and caching):
```sql
CREATE TABLE user_sessions (
  session_id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(user_id),
  matched_schemes JSONB,
  session_start TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  session_end TIMESTAMP,
  language_used VARCHAR(5)
);
```

### Data Flow

**User Profile Creation Flow**:
1. User enters profile information through UI or voice
2. ProfileValidator validates each field
3. Valid profile encrypted and stored in users table
4. Profile cached locally for offline access
5. Return success with userId

**Eligibility Matching Flow**:
1. Retrieve user profile from cache or database
2. Fetch all active schemes (filtered by state if applicable)
3. For each scheme, evaluate eligibility rules against profile
4. Generate explanation for matched schemes
5. Rank matches by relevance score
6. Return sorted list of MatchingResults
7. Cache results for offline access

**Application Guide Generation Flow**:
1. User selects a scheme from matched results
2. Retrieve complete scheme details including documents and steps
3. Generate formatted application guide
4. Translate guide to user's preferred language
5. Highlight common rejection reasons relevant to user profile
6. Return ApplicationGuide object


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Profile Validation Correctness

*For any* user profile input, the validation system should accept profiles where age is between 0 and 120 (inclusive) and income is non-negative, and reject all other profiles with appropriate error messages indicating which fields are invalid.

**Validates: Requirements 1.3, 1.4**

### Property 2: Incomplete Profile Detection

*For any* user profile with one or more required fields missing (age, gender, income, education, occupation, state, district), the validator should identify all missing fields and return them in the validation error list.

**Validates: Requirements 1.2**

### Property 3: Profile Persistence Round-Trip

*For any* valid user profile, storing the profile then retrieving it by userId should produce an equivalent profile with all fields matching the original values.

**Validates: Requirements 1.7**

### Property 4: Eligibility Matching Correctness

*For any* user profile and scheme database, all schemes returned as eligible matches must satisfy every eligibility rule when evaluated against the user profile, and no eligible schemes should be omitted from the results.

**Validates: Requirements 2.2**

### Property 5: Matching Result Completeness

*For any* eligible scheme match, the matching result must include the scheme name, benefit amount (if available), and a non-empty eligibility explanation describing why the user qualifies.

**Validates: Requirements 2.3**

### Property 6: Relevance-Based Ranking

*For any* list of matching results, schemes should be ordered such that schemes with higher benefit amounts and closer application deadlines appear before schemes with lower benefits and distant deadlines.

**Validates: Requirements 2.4**

### Property 7: Explanation Sentence Length

*For any* scheme explanation generated by the system, all sentences should be 20 words or fewer to ensure readability for users with limited education.

**Validates: Requirements 3.2**

### Property 8: Eligibility Explanation Traceability

*For any* matched scheme, the eligibility explanation must reference the specific user profile fields and eligibility rule values that caused the match, making it clear why the user qualifies.

**Validates: Requirements 3.3**

### Property 9: Language Translation Completeness

*For any* supported regional language selection, all user-facing text (UI labels, scheme descriptions, application guides) must be displayed in the selected language with no English text appearing except for proper nouns and technical terms that have no translation.

**Validates: Requirements 3.5, 6.2, 6.3**

### Property 10: Application Guide Completeness

*For any* scheme, the generated application guide must include: (1) sequentially numbered steps, (2) all required documents from the scheme's document list, (3) submission method and location, and (4) deadline information if the scheme has a deadline.

**Validates: Requirements 4.1, 4.2, 4.3, 4.6**

### Property 11: Online Submission Link Presence

*For any* scheme that supports online submission, the application guide must include a valid URL to the online application form.

**Validates: Requirements 4.5**

### Property 12: Rejection Reasons Presence

*For any* scheme, the system must return a non-empty list of common rejection reasons when requested.

**Validates: Requirements 5.1**

### Property 13: Translation Fallback Behavior

*For any* content that cannot be translated to the selected language, the system must display the content in English and include a notification indicating that translation is unavailable.

**Validates: Requirements 6.5**

### Property 14: Offline Cache Indicator

*For any* scheme information displayed while the system is offline, a staleness indicator must be present in the UI to inform users they are viewing cached data.

**Validates: Requirements 8.5, 12.3**

### Property 15: Scheme Update Round-Trip

*For any* existing scheme, updating one or more fields then retrieving the scheme should return the updated values for all modified fields while preserving unchanged fields.

**Validates: Requirements 9.3**

### Property 16: Inactive Scheme Exclusion

*For any* scheme marked as inactive, the scheme should not appear in eligibility matching results for any user profile.

**Validates: Requirements 9.4**

### Property 17: Scheme Validation Completeness

*For any* scheme submitted for storage, the validation system should reject schemes missing required fields (name, description, benefits, eligibility rules) and accept schemes with all required fields present.

**Validates: Requirements 9.5**

### Property 18: Analytics Data Anonymization

*For any* user profile stored for analytics purposes, the anonymized version must not contain personally identifiable information such as exact age (use age ranges), exact income (use income brackets), or location more specific than state level.

**Validates: Requirements 10.4**

### Property 19: Profile Deletion Completeness

*For any* user profile, after deletion is requested, subsequent attempts to retrieve the profile by userId should return null or indicate the profile does not exist.

**Validates: Requirements 10.5**

### Property 20: Dynamic Rule Evaluation

*For any* profile attribute name, the eligibility engine should be able to evaluate rules that reference that attribute using any supported operator (equals, greaterThan, lessThan, in, notIn).

**Validates: Requirements 11.3**

### Property 21: Offline Matching Functionality

*For any* user profile and cached scheme database, the eligibility matching should produce the same results when operating offline as it would when online (assuming the cached schemes are up-to-date).

**Validates: Requirements 12.2**

### Property 22: Offline Feature Disabling

*For any* feature that requires real-time server data (application submission, deadline validation), when the system is offline, these features should be disabled or hidden from the user interface.

**Validates: Requirements 12.6**

## Error Handling

The system must handle errors gracefully to maintain usability for non-technical users:

### Input Validation Errors
- **Invalid Age**: Display "Please enter your age between 0 and 120 years"
- **Invalid Income**: Display "Please enter a valid income amount (0 or greater)"
- **Missing Required Fields**: List all missing fields with clear labels
- **Invalid State/District**: Display "Please select a valid state and district from the list"

### Network Errors
- **Connection Timeout**: Display "Unable to connect. Showing saved information from your last visit" and switch to offline mode
- **Server Error**: Display "Service temporarily unavailable. Please try again in a few minutes"
- **Slow Connection**: Show loading indicator with message "Loading on slow connection, please wait..."

### Data Errors
- **No Schemes Found**: Display "We couldn't find any schemes matching your profile right now. New schemes are added regularly, so please check back soon"
- **Scheme Details Unavailable**: Display "Details for this scheme are temporarily unavailable. Please try again later"
- **Translation Unavailable**: Display content in English with banner "Translation not available for this content"

### Voice Interface Errors
- **Speech Not Recognized**: Display "We couldn't understand that. Please try speaking again or use text input"
- **Microphone Access Denied**: Display "Please allow microphone access to use voice input"
- **Voice Not Supported**: Display "Voice input is not available on this device. Please use text input"

### Cache/Storage Errors
- **Storage Full**: Display "Device storage is full. Please free up space to save your information"
- **Cache Corruption**: Clear cache and display "We need to reload scheme information. This may take a moment"

### Error Recovery Strategies
1. **Automatic Retry**: Network requests retry up to 3 times with exponential backoff
2. **Graceful Degradation**: Fall back to cached data when server is unavailable
3. **User Guidance**: Provide clear next steps for every error condition
4. **Error Logging**: Log errors for debugging while preserving user privacy

## Testing Strategy

The testing strategy employs a dual approach combining unit tests for specific scenarios and property-based tests for comprehensive coverage:

### Unit Testing Approach

Unit tests focus on:
- **Specific Examples**: Concrete test cases demonstrating correct behavior (e.g., a specific user profile matching a specific scheme)
- **Edge Cases**: Boundary conditions like age = 0, age = 120, income = 0, empty scheme database
- **Error Conditions**: Invalid inputs, network failures, missing data
- **Integration Points**: Component interactions like ProfileValidator → EligibilityEngine → MatchingRanker

Unit tests should be concise and focused on demonstrating that individual components work correctly for known inputs. Avoid writing excessive unit tests since property-based tests will cover broad input ranges.

### Property-Based Testing Approach

Property-based tests verify universal correctness properties across randomly generated inputs. Each property test should:
- Run a minimum of 100 iterations to ensure statistical coverage
- Generate diverse, realistic test data (profiles, schemes, rules)
- Reference the specific design property being validated
- Use appropriate generators for domain-specific data

**Test Configuration**:
- Minimum iterations: 100 per property test
- Tag format: `Feature: government-scheme-eligibility-engine, Property {N}: {property title}`
- Each correctness property must have exactly one corresponding property-based test

**Property-Based Testing Library**:
For TypeScript/JavaScript implementation, use **fast-check** library:
```typescript
import fc from 'fast-check';

// Example property test structure
test('Property 4: Eligibility Matching Correctness', () => {
  fc.assert(
    fc.property(
      userProfileArbitrary(),
      schemeArrayArbitrary(),
      (profile, schemes) => {
        const matches = eligibilityEngine.evaluateEligibility(profile, schemes);
        // Verify all returned matches satisfy eligibility rules
        return matches.every(match => 
          match.scheme.eligibilityRules.every(rule =>
            evaluateRule(profile, rule)
          )
        );
      }
    ),
    { numRuns: 100 }
  );
});
```

### Test Data Generators

Property tests require custom generators for domain-specific data:

**User Profile Generator**:
```typescript
const userProfileArbitrary = () => fc.record({
  userId: fc.uuid(),
  age: fc.integer({ min: 0, max: 120 }),
  gender: fc.constantFrom('male', 'female', 'other'),
  incomeLevel: fc.float({ min: 0, max: 10000000, noNaN: true }),
  educationLevel: fc.constantFrom('no_formal', 'primary', 'secondary', 'higher_secondary', 'graduate', 'postgraduate'),
  occupation: fc.string({ minLength: 1, maxLength: 50 }),
  state: fc.constantFrom('Maharashtra', 'Tamil Nadu', 'Karnataka', 'West Bengal', 'Uttar Pradesh'),
  district: fc.string({ minLength: 1, maxLength: 50 }),
  category: fc.constantFrom('general', 'obc', 'sc', 'st', 'ews'),
  createdAt: fc.date(),
  updatedAt: fc.date()
});
```

**Scheme Generator**:
```typescript
const schemeArbitrary = () => fc.record({
  schemeId: fc.uuid(),
  name: fc.string({ minLength: 5, maxLength: 100 }),
  description: fc.string({ minLength: 20, maxLength: 500 }),
  benefits: fc.string({ minLength: 10, maxLength: 200 }),
  benefitAmount: fc.option(fc.float({ min: 1000, max: 1000000 })),
  eligibilityRules: fc.array(eligibilityRuleArbitrary(), { minLength: 1, maxLength: 5 }),
  requiredDocuments: fc.array(documentArbitrary(), { minLength: 1, maxLength: 10 }),
  applicationProcess: fc.array(applicationStepArbitrary(), { minLength: 1, maxLength: 15 }),
  isActive: fc.boolean(),
  commonRejectionReasons: fc.array(fc.string({ minLength: 10, maxLength: 100 }), { minLength: 1, maxLength: 5 })
});
```

**Eligibility Rule Generator**:
```typescript
const eligibilityRuleArbitrary = () => fc.record({
  ruleId: fc.uuid(),
  field: fc.constantFrom('age', 'gender', 'incomeLevel', 'educationLevel', 'state', 'category'),
  operator: fc.constantFrom('equals', 'greaterThan', 'lessThan', 'greaterThanOrEqual', 'lessThanOrEqual', 'in'),
  value: fc.anything(), // Value depends on field type
  logicalOperator: fc.constantFrom('AND', 'OR')
});
```

### Test Coverage Goals

- **Unit Test Coverage**: 80% code coverage for critical paths
- **Property Test Coverage**: All 22 correctness properties implemented as property tests
- **Integration Test Coverage**: End-to-end flows for main user journeys
- **Performance Test Coverage**: Load testing for 10,000 concurrent users

### Testing Priorities

1. **Critical Path**: Eligibility matching correctness (Property 4)
2. **Data Integrity**: Profile and scheme persistence (Properties 3, 15, 19)
3. **User Experience**: Language support and offline functionality (Properties 9, 14, 21)
4. **Security**: Data anonymization and validation (Properties 1, 18)
5. **Extensibility**: Dynamic rule evaluation (Property 20)

### Continuous Testing

- Run unit tests on every commit
- Run property tests on every pull request
- Run full test suite including integration tests nightly
- Monitor test execution time and optimize slow tests
- Track flaky tests and fix or remove them

