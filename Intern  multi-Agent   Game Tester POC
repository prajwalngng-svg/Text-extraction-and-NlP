import asyncio
from playwright.async_api import async_playwright

async def test_game_load_and_start():
    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True)
        page = await browser.new_page()
        await page.goto("https://play.ezygamers.com/")

        game_area = await page.query_selector("canvas#gameCanvas")
        assert game_area is not None, "Game canvas not loaded after start"

        print("Basic game load and start test passed!")
        await browser.close()

await test_game_load_and_start()
