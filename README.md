# Hotel-menu-python
#define the menu of restaurant

Menu = {
    "pizza" : 100,
    "burger" : 80,
    "salad" : 40,
    "coffee" : 25,
    "pasta" : 80,
}

#greet
print("Welcome to python restaurant")
print("Pizza : 100 \nBurger : 80 \nSalad : 40 \nCoffee : 25 \nPasta : 80")

Order_total = 0

item_1 = input("Enter the item you want to order : ")
if item_1 in Menu:
    Order_total += Menu[item_1]
    print(f"Your item {item_1} has been added to your order")
else:
    print(f"Ordered item {item_1} is not available yet ")


another_order = input("Want to add another item ? Yes OR NO ")
if another_order == "Yes":
    item_2 = input("Enter the second item : ")
    if item_2 in Menu:
        Order_total += Menu[item_2]
        print(f"item {item_2} is added to your menu")

    else:
        print(f"item {item_2} is not avail yet")

print(f"Total amount to pay = {Order_total}"
