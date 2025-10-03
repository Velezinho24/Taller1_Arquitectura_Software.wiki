# Self-critical review.

After analyzing the entire project again, we realized that the code has some good aspects where it applies the parameters seen in class, but there are still quite a few flaws and things to improve, especially in terms of security, since that was a factor we didn't pay much attention to when developing this project. So I will proceed to comment on each parameter individually.

### 1. USABILITY

#### Positive aspects:
* Clean and modern interface implemented with Bootstrap
* Clear and responsive navigation system
* Support for multiple languages (Spanish and Portuguese)
* Character counter in forms
* Consistent design across all pages

#### Areas for improvement:
* Implementation of more informative loading messages
* Real-time form validation
* Incorporation of contextual help
* Improved accessibility

### 2. COMPATIBILITY

#### Positive aspects:
* Use of Django version 5.1
* Standard and well-maintained dependencies
* Responsive design with Bootstrap 5

#### Areas for improvement:
* Specification of exact versions in requirements.txt
* Inclusion of documentation on compatible versions
* Implementation of tests in different browsers

### 3. PERFORMANCE

#### Positive aspects:
* Use of CDN for static resources
* Character limit in forms (2000)
* Limit on the size of processed texts (4000)
* Timeout configured in HTTP requests

#### Areas for improvement:
* Implementation of cache for OpenAI API responses
* Incorporation of static resource compression
* Implementation of lazy loading for images
* Optimization of database queries

### 4. SECURITY

#### Positive aspects:
* User authentication system implemented
* Use of CSRF tokens in forms
* Django security middleware enabled
* Implementation of the @login_required decorator in sensitive views
* Form validation system implemented

#### Areas for improvement:
* SECRET_KEY exposed in settings.py
* DEBUG enabled in production
* Absence of rate limiting in APIs
* API keys (OpenAI) unprotected in environment variables
* Lack of URL validation in the verification form
* Need to implement HTTPS
* Need for a more robust password policy
* Pending configuration of security headers (HSTS, CSP)
* Need to implement protection against brute force attacks
* Pending sanitization of user input


# Dependency inversion.

The dependency inversion principle was implemented in the news verification functionality. Since this view has several direct dependencies, a services folder was created in the verification app, where all the code for this was implemented.

The original implementation had several design issues:

#### Direct Dependencies
- OpenAI client directly in the view
- BeautifulSoup for web scraping
- Django model for storage

#### Identified Problems
- High coupling between components
- Difficulty performing unit tests
- Difficulty changing implementations
- Violation of the Single Responsibility Principle

## New Architecture

### 2.1 Defined Interfaces

```python
class NewsExtractor(ABC):
    @abstractmethod
    def extract_content(self, source: str) -> Tuple[str, str, str, str]:
        “”"
        Extract content from a news source
        Returns: (article_text, title, author, date)
        “”"
        pass

class AIAnalyzer(ABC):
    @abstractmethod
    def analyze_news(self, title: str, author: str, date: str, text: str, language: str) -> Tuple[str, int]:
        “”"
        Analyze news content and return credibility assessment
        Returns: (explanation, score)
        “”"
        pass

class NewsStorage(ABC):
    @abstractmethod
    def store_analysis(self, user_id: int, title: str, author: str, date: str, 
                      url: Optional[str], text: str, score: int, explanation: str) -> None:
        “”“Store the results of a news analysis”“”
        pass
```


### 2.2 Specific implementations

#### WebNewsExtractor
```python
class WebNewsExtractor(NewsExtractor):
    def extract_content(self, url: str) -> Tuple[str, str, str, str]:
        # Implementación para extracción web usando BeautifulSoup
```

#### OpenAIAnalyzer
```python
class OpenAIAnalyzer(AIAnalyzer):
    def analyze_news(self, title: str, author: str, date: str, text: str, language: str) -> Tuple[str, int]:
        # Implementación usando OpenAI
```

#### DjangoNewsStorage
```python
class DjangoNewsStorage(NewsStorage):
    def store_analysis(self, user_id: int, title: str, author: str, date: str, ...):
        # Implementación usando Django ORM
```

### 2.3 Coordinator Class

```python
class NewsVerifier:
    def __init__(self, extractor, analyzer, storage):
        self.extractor = extractor
        self.analyzer = analyzer
        self.storage = storage

    def verify_from_url(self, url: str, user_id: int, language: str):
        # Coordina el proceso de verificación
```


## Benefits

### 1. Decoupling
- Interchangeable implementations
- Ease of adding new implementations
- Independence between layers

### 2. Testability
- Ease of creating mocks
- Independent unit tests
- Improved code coverage

### 3. Maintainability
- Clear separation of responsibilities
- Modular and organized code
- Ease of debugging

### 4. Extensibility
- New content extractors
- Different AI services
- Multiple storage methods

## Examples of Extensibility

### New Extractor for PDFs
```python
class PDFNewsExtractor(NewsExtractor):
    def extract_content(self, source: str) -> Tuple[str, str, str, str]:
        # Specific implementation for PDFs
        pdf = PDFReader(source)
        text = pdf.extract_text()
        return text, pdf.title, pdf.author, pdf.date
```

### Alternative AI Service
```python
class AzureAIAnalyzer(AIAnalyzer):
    def analyze_news(self, title: str, author: str, date: str, text: str, language: str) -> Tuple[str, int]:
        # Implementation using Azure AI
        azure_client = AzureAI()
        result = azure_client.analyze_content(text)
        return result.explanation, result.confidence_score
```



## View use

```python
# Crear instancias de los servicios
news_verifier = NewsVerifier(
    extractor=WebNewsExtractor(),
    analyzer=OpenAIAnalyzer(),
    storage=DjangoNewsStorage())


@login_required
def show_result(request):
    try:
        if url := request.session.get(“url”):
            result_data = news_verifier.verify_from_url(url, request.user.id, request.LANGUAGE_CODE)
        elif text := request.session.get(“text”):
            result_data = news_verifier.verify_from_text(text, request.user.id, request. LANGUAGE_CODE)
        else:
            return redirect(“verification:verify_link”)

        return render(request, “ai_result.html”, result_data)
    except Exception as e:
        return render(request, “ai_result.html”, {“error”: str(e)})
```


# Application of Python design patterns.

Improvements were implemented in the **accounts** app, which handles login and signup, applying design patterns to make the code cleaner, more scalable, and easier to maintain.  

---

## Changes made

### 1. **Factory Method** pattern
- File created: `accounts/factories.py`  
- The `UserFactory` class was created to centralize user creation.  
- Previously, the `signup_view` view called `User.objects.create_user` directly.  
- Now, creation goes through `UserFactory.create_user()`.  

**Benefits:**
- Decouples user creation logic from views.  
- Makes it easier to add **roles** or additional validations without touching `views.py`.  

---

### 2. **Facade** pattern
- File created: `accounts/services/auth_service.py`
- The `AuthService` class was created, which acts as an authentication **facade**:  

  - `signup(request, username, password1, password2)`  
  - `signin(request, username, password)`  
  - `signout(request)`  

- The views (`signup_view`, `login_view`, `logout_view`) now delegate to `AuthService`.  

**Benefits:**
- Centralizes all authentication logic in a single file.  
- Cleaner views, focused only on user interaction.  
- Facilitates maintenance: if authentication changes, only `AuthService` is modified.  

---

### 3. Refactor `views.py`
- Modified file: `accounts/views.py`
- The `signup_view`, `login_view`, and `logout_view` functions were simplified to use `AuthService`.

**Benefits:**
- Views follow the **Single Responsibility** principle.
- Clearer code with less duplication.

---

# Application of Django design patterns.
