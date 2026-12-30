# Python Day 100 Notes: End-to-End Testing

An end-to-end test uses the app **like a real person**, through the browser.
```bash
pip install pytest-playwright
playwright install
```
```python
from playwright.sync_api import Page, expect

def test_login(page: Page):
    page.goto("http://localhost:4200/login")
    page.get_by_label("Email").fill("a@b.com")
    page.get_by_label("Password").fill("secret123")
    page.get_by_role("button", name="Login").click()
    expect(page.get_by_text("Welcome")).to_be_visible()
```
Change the labels to match your page. Keep a few for key journeys.
**Practice:** test a wrong password.
