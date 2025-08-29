# Python-Backup-Utility
A lightweight, customizable backup tool written in Python that helps you easily copy or compress project folders with timestamps, logging, and a simple GUI.

✨ Features

📂 Folder Backup – Copy entire directories to a chosen destination.

🕒 Timestamped Backups – Automatically add date and program version to backup names (e.g., backup_2025-05-01_v227-3-3).

🛡️ Error Handling – Gracefully handles missing folders, permission issues, or file errors.

📝 Logging System – Creates a .log file recording backup time, status, file count, and duration.

📦 Compression Option – Choose between plain copy or .zip compressed backups.

🖥️ Tkinter GUI – Simple interface to select source/destination folders and trigger backups.

⚙️ Config File (JSON) – Save user preferences like default folders or backup intervals.

## Here is  the code 
```bash
# Record Management System

import json
import csv

class Record:
    def __init__(self, record_id, title, author, year):
        self.record_id = record_id
        self.title = title
        self.author = author
        self.year = year

    def to_dict(self):
        return {
            'ID': self.record_id,
            'Title': self.title,
            'Author': self.author,
            'Year': self.year
        }

def add_record(record):
    with open('records.json', 'a') as file:
        json.dump(record.to_dict(), file)
        file.write('\n')

def display_all_records():
    try:
        with open('records.json', 'r') as file:
            for line in file:
                record = json.loads(line)
                print(record)
    except FileNotFoundError:
        print("No records found.")

def search_record_by_id(record_id):
    try:
        with open('records.json', 'r') as file:
            for line in file:
                record = json.loads(line)
                if record['ID'] == record_id:
                    print(record)
                    return
        print("Record not found.")
    except FileNotFoundError:
        print("No records found.")

def delete_record(record_id):
    records = []
    found = False
    try:
        with open('records.json', 'r') as file:
            for line in file:
                record = json.loads(line)
                if record['ID'] != record_id:
                    records.append(record)
                else:
                    found = True
        if found:
            with open('records.json', 'w') as file:
                for record in records:
                    json.dump(record, file)
                    file.write('\n')
            print("Record deleted.")
        else:
            print("Record not found.")
    except FileNotFoundError:
        print("No records found.")

def update_record(record_id, new_title=None, new_author=None, new_year=None):
    records = []
    found = False
    try:
        with open('records.json', 'r') as file:
            for line in file:
                record = json.loads(line)
                if record['ID'] == record_id:
                    if new_title:
                        record['Title'] = new_title
                    if new_author:
                        record['Author'] = new_author
                    if new_year:
                        record['Year'] = new_year
                    found = True
                records.append(record)
        if found:
            with open('records.json', 'w') as file:
                for record in records:
                    json.dump(record, file)
                    file.write('\n')
            print("Record updated.")
        else:
            print("Record not found.")
    except FileNotFoundError:
        print("No records found.")

def sort_records(by='Title'):
    records = []
    try:
        with open('records.json', 'r') as file:
            for line in file:
                records.append(json.loads(line))
        records.sort(key=lambda x: x[by])
        for record in records:
            print(record)
    except FileNotFoundError:
        print("No records found.")

def export_to_csv():
    try:
        with open('records.json', 'r') as json_file, open('records.csv', 'w', newline='') as csv_file:
            writer = csv.writer(csv_file)
            writer.writerow(['ID', 'Title', 'Author', 'Year'])
            for line in json_file:
                record = json.loads(line)
                writer.writerow([record['ID'], record['Title'], record['Author'], record['Year']])
        print("Exported to records.csv")
    except FileNotFoundError:
        print("No records found.")

def main_menu():
    while True:
        print("\n1. Add Record")
        print("2. Display All Records")
        print("3. Search Record by ID")
        print("4. Delete Record")
        print("5. Update Record")
        print("6. Sort Records")
        print("7. Export to CSV")
        print("8. Exit")
        choice = input("Enter your choice: ")
        
        if choice == '1':
            record_id = input("Enter ID: ")
            title = input("Enter Title: ")
            author = input("Enter Author: ")
            year = input("Enter Year: ")
            add_record(Record(record_id, title, author, year))
        elif choice == '2':
            display_all_records()
        elif choice == '3':
            record_id = input("Enter ID to search: ")
            search_record_by_id(record_id)
        elif choice == '4':
            record_id = input("Enter ID to delete: ")
            delete_record(record_id)
        elif choice == '5':
            record_id = input("Enter ID to update: ")
            new_title = input("Enter new Title (leave blank to skip): ")
            new_author = input("Enter new Author (leave blank to skip): ")
            new_year = input("Enter new Year (leave blank to skip): ")
            update_record(record_id, new_title or None, new_author or None, new_year or None)
        elif choice == '6':
            sort_by = input("Sort by (Title/Year): ")
            sort_records(by=sort_by)
        elif choice == '7':
            export_to_csv()
        elif choice == '8':
            break
        else:
            print("Invalid choice. Please try again.")

if __name__ == "__main__":
    main_menu()
