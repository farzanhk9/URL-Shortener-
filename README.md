import json
import random
import string
from pathlib import Path

DATABASE = "links.json"


class URLShortener:
    def __init__(self):
        self.db_file = Path(DATABASE)

        if not self.db_file.exists():
            self.db_file.write_text("{}")

    def load(self):
        with open(self.db_file, "r", encoding="utf-8") as f:
            return json.load(f)

    def save(self, data):
        with open(self.db_file, "w", encoding="utf-8") as f:
            json.dump(data, f, indent=4)

    def generate_code(self, length=6):
        chars = string.ascii_letters + string.digits

        while True:
            code = "".join(
                random.choice(chars)
                for _ in range(length)
            )

            if code not in self.load():
                return code

    def shorten(self, url):
        data = self.load()

        code = self.generate_code()

        data[code] = url

        self.save(data)

        return code

    def expand(self, code):
        data = self.load()

        return data.get(code)


def main():
    shortener = URLShortener()

    while True:

        print("\n=== URL Shortener ===")
        print("1. Shorten URL")
        print("2. Get Original URL")
        print("3. Exit")

        choice = input("Select: ")

        if choice == "1":

            url = input("Enter URL: ")

            code = shortener.shorten(url)

            print(
                f"\nShort URL: short.ly/{code}"
            )

        elif choice == "2":

            code = input("Enter code: ")

            url = shortener.expand(code)

            if url:
                print("\nOriginal URL:")
                print(url)
            else:
                print("Not found.")

        elif choice == "3":
            break

        else:
            print("Invalid choice")


if __name__ == "__main__":
    main()
