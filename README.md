import datetime
import re

receipt_number = 1
valid_codes = []
customer_records = {}

def input_name():
   
    while True:
        name = input("Enter customer name: ").strip()
        if not name:
            print("Must enter name.\n")
        elif not re.match(r'^[A-Za-z ]+$', name):
            print("Invalid name. Please enter a valid name.\n")
        else:
            return name.title()  
def input_weight():
  
    while True:
        weight_input = input("Enter laundry weight (kg): ").strip()
        if not weight_input:
            print("Must put laundry weight.\n")
            continue
        try:
            weight = float(weight_input)
            if weight <= 0:
                print("Invalid weight. Must be greater than 0.\n")
                continue
            return weight
        except ValueError:
            print("Invalid weight input. Please enter a number.\n")

def compute_cost(weight):
    return weight * 25

def process_payment(total):
    print(f"\nTotal payment to be made: ₱{total:.2f}")
    while True:
        try:
            payment = float(input("Enter payment amount (₱): "))
            if payment >= total:
                change = payment - total
                print(f"Payment accepted. Change: ₱{change:.2f}")
                return payment, change
            else:
                print("Insufficient payment. Please pay the full amount.")
        except ValueError:
            print("Invalid input. Please enter a valid number.")

def print_receipt(name, weight, total, payment, change, code, pickup=False):
    now = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    if not pickup:
        print("\n======= LAUNDRY RECEIPT =======")
        print(f"Date & Time     : {now}")
        print(f"Customer Name   : {name}")
        print(f"Laundry Weight  : {weight} kg")
        print(f"Rate per kg     : ₱25.00")
        print(f"-------------------------------")
        print(f"Total Amount    : ₱{total:.2f}")
        print(f"Payment Given   : ₱{payment:.2f}")
        print(f"Change          : ₱{change:.2f}")
        print(f"Pickup Code     : {code:02d}")
        print("===============================")
        print("Thank you for trusting our service!\n")
    else:
        print("\n======= PICKUP RECEIPT =======")
        print(f"Date & Time     : {now}")
        print(f"Customer Name   : {name}")
        print(f"Laundry Weight  : {weight} kg")
        print(f"Total Paid      : ₱{total:.2f}")
        print(f"Pickup Code     : {code:02d}")
        print("===============================")
        print("Laundry successfully released!\n")

def customer():
    print("\n---- CUSTOMER ----")
    code = input("Enter pickup code: ")
    if code in valid_codes:
        info = customer_records.get(code)
        if info:
            print_receipt(info["name"], info["weight"], info["total"],
                          info["payment"], info["change"], int(code), pickup=True)
        valid_codes.remove(code)
        customer_records.pop(code, None)
    else:
        print("Invalid or unregistered code.\n")

def laundry_staff():
    global receipt_number
    print("\n---- LAUNDRY STAFF ----")

    name = input_name()      
    w = input_weight()       

    total = compute_cost(w)
    payment, change = process_payment(total)

    print_receipt(name, w, total, payment, change, receipt_number)

    code_str = f"{receipt_number:02d}"
    valid_codes.append(code_str)
    customer_records[code_str] = {
        "name": name,
        "weight": w,
        "total": total,
        "payment": payment,
        "change": change
    }
    receipt_number += 1

while True:
    print("1. Laundry Staff\n2. Customer\n3. Exit")
    role = input("Choose: ")
    if role == "1":
        laundry_staff()
    elif role == "2":
        customer()
    elif role == "3":
        print("Thank you and come again!!")
        break
    else:
        print("Invalid choice.\n")# LAUNDRY-DROP-OFF-RECEIPT-
P3 FINAL PROJECT - ITE 260
