import requests, re

url = "https://www.example.com"
html = requests.get(url).text

title = re.search(r"<title>(.*?)</title>", html)
if title:
    with open("title.txt", "w") as file:
        file.write(title.group(1))

print("Webpage title saved to title.txt")
