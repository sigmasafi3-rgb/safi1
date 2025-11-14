# safi1
# why is it not starting ?


import tkinter as tk
from tkinter import messagebox
from functools import partial
import random

# ------------------------ USERS ------------------------
users = {
    "customer": {"password": "123", "role": "customer"},
    "manager": {"password": "123", "role": "manager"},
    "safi": {"password": "123456789", "role": "finance"}
}

# ------------------------ PRODUCTS ------------------------
products = [
    {"name": "Apple Juice", "price": 3.0, "category": "Juice", "color": "#ffa500"},
    {"name": "Mango Juice", "price": 3.5, "category": "Juice", "color": "#ffa500"},
    {"name": "Orange Juice", "price": 3.0, "category": "Juice", "color": "#ffa500"},
    {"name": "Lemonade", "price": 2.5, "category": "Juice", "color": "#ffa500"},
    {"name": "Tomato", "price": 1.5, "category": "Veg", "color": "#7fff7f"},
    {"name": "Cucumber", "price": 1.2, "category": "Veg", "color": "#7fff7f"},
    {"name": "Carrot", "price": 1.0, "category": "Veg", "color": "#7fff7f"},
    {"name": "Lettuce", "price": 2.0, "category": "Veg", "color": "#7fff7f"},
    {"name": "Burger", "price": 5.0, "category": "Fastfood", "color": "#ff7f7f"},
    {"name": "Pizza", "price": 7.0, "category": "Fastfood", "color": "#ff7f7f"},
    {"name": "Fries", "price": 3.0, "category": "Fastfood", "color": "#ff7f7f"},
    {"name": "Shawarma", "price": 4.0, "category": "Fastfood", "color": "#ff7f7f"},
    {"name": "Bread", "price": 2.0, "category": "Grocery", "color": "#fff68f"},
    {"name": "Milk", "price": 2.5, "category": "Grocery", "color": "#fff68f"},
    {"name": "Eggs", "price": 3.0, "category": "Grocery", "color": "#fff68f"},
    {"name": "Butter", "price": 4.0, "category": "Grocery", "color": "#fff68f"},
]

# ------------------------ GLOBALS ------------------------
cart = []
sales_data = {}
total_sales = 0.0
stock_data = {p["name"]: 20 for p in products}  # Initial stock
product_stock_labels = {}

# ------------------------ MAIN WINDOW ------------------------
root = tk.Tk()
root.title("POS System")
root.state("zoomed")
root.config(bg="#f0f0f0")

# ------------------------ LOGIN FRAME ------------------------
login_frame = tk.Frame(root, bg="#f0f0f0")
login_frame.pack(expand=True, fill="both")

inner = tk.Frame(login_frame, bg="#f0f0f0")
inner.place(relx=0.5, rely=0.5, anchor="center")

tk.Label(inner, text="🛒 POS System Login", font=("Arial", 32, "bold"), bg="#f0f0f0").pack(pady=(0,30))
tk.Label(inner, text="Username:", font=("Arial",18), bg="#f0f0f0").pack()
username_entry = tk.Entry(inner, font=("Arial",18), width=25)
username_entry.pack(pady=5)
tk.Label(inner, text="Password:", font=("Arial",18), bg="#f0f0f0").pack()
password_entry = tk.Entry(inner, show="*", font=("Arial",18), width=25)
password_entry.pack(pady=5)
tk.Button(inner, text="Login", font=("Arial",18,"bold"), bg="#4CAF50", fg="white",
          width=12, command=lambda: login()).pack(pady=20)

# ------------------------ LOGIN FUNCTION ------------------------
def login():
    username = username_entry.get().lower()
    password = password_entry.get()
    if username in users and users[username]["password"] == password:
        role = users[username]["role"]
        open_dashboard(role)
    else:
        messagebox.showerror("Login Failed","Invalid username or password!")

# ------------------------ DASHBOARD ------------------------
def open_dashboard(role):
    login_frame.pack_forget()
    dash = tk.Frame(root, bg="#f0f0f0")
    dash.pack(fill="both", expand=True)

    top = tk.Frame(dash, bg="#4CAF50", height=50)
    top.pack(fill="x")
    tk.Label(top, text=f"Logged in as: {role.capitalize()}", font=("Arial",16),
             bg="#4CAF50", fg="white").pack(side="left", padx=20)
    tk.Button(top,text="Logout", font=("Arial",14,"bold"), bg="red", fg="white",
              command=lambda: logout(dash)).pack(side="right", padx=20, pady=5)

    if role=="customer":
        customer_view(dash)
    elif role=="manager":
        manager_view(dash)
    elif role=="finance":
        safi_view(dash)

# ------------------------ CUSTOMER VIEW ------------------------
def customer_view(parent):
    global cart
    cart=[]

    main = tk.Frame(parent,bg="#f0f0f0")
    main.pack(fill="both",expand=True)

    left = tk.Frame(main,bg="#d9d9d9", width=220)
    left.pack(side="left",fill="y")
    center = tk.Frame(main,bg="#ffffff")
    center.pack(side="left",fill="both",expand=True)
    right_frame = tk.Frame(main,bg="#f5f5f5", width=300, relief="ridge", bd=2)
    right_frame.pack(side="right", fill="y", padx=10, pady=10)

    tk.Label(right_frame, text="🛒 Cart Summary", font=("Arial",22,"bold"), bg="#f5f5f5").pack(pady=10)
    list_frame = tk.Frame(right_frame,bg="#f5f5f5")
    list_frame.pack(padx=10,pady=10, fill="both",expand=True)
    scrollbar = tk.Scrollbar(list_frame)
    scrollbar.pack(side="right",fill="y")
    cart_listbox = tk.Listbox(list_frame,font=("Arial",18), width=25, yscrollcommand=scrollbar.set)
    cart_listbox.pack(side="left",fill="both",expand=True)
    scrollbar.config(command=cart_listbox.yview)

    total_items_label = tk.Label(right_frame, text="Items: 0", font=("Arial",18,"bold"), bg="#f5f5f5")
    total_items_label.pack(pady=5)
    total_label = tk.Label(right_frame, text="Total: $0.00", font=("Arial",18,"bold"), bg="#f5f5f5")
    total_label.pack(pady=5)

    def update_cart_display():
        cart_listbox.delete(0,tk.END)
        for item in cart:
            cart_listbox.insert(tk.END,f"{item['name']} x {item['qty']}")
        total = sum(i['price']*i['qty'] for i in cart)
        total_items = sum(i['qty'] for i in cart)
        total_label.config(text=f"Total: ${total:.2f}")
        total_items_label.config(text=f"Items: {total_items}")

    def add_to_cart(p,qv):
        qty = qv.get()
        if qty <=0 or stock_data[p["name"]]<qty:
            messagebox.showwarning("Stock", f"Not enough stock for {p['name']}")
            return
        for item in cart:
            if item["name"]==p["name"]:
                item["qty"]+=qty
                break
        else:
            cart.append({"name":p["name"],"price":p["price"],"qty":qty})
        sales_data[p["name"]] = sales_data.get(p["name"],0)+qty
        stock_data[p["name"]] -= qty
        update_cart_display()
        # update stock label
        lbl = product_stock_labels[p["name"]]
        count = stock_data[p["name"]]
        color = "green" if count>10 else "orange" if count>5 else "red"
        lbl.config(text=f"Stock: {count}", fg=color)

    def pay():
        global total_sales
        total = sum(i["price"]*i["qty"] for i in cart)
        if total==0:
            messagebox.showwarning("Empty","No items in cart.")
            return
        total_sales+=total
        messagebox.showinfo("Paid", f"Payment Successful!\nTotal: ${total:.2f}")
        cart.clear()
        update_cart_display()

    tk.Button(right_frame,text="Pay", font=("Arial",18,"bold"), bg="#4CAF50", fg="white",
              width=15, command=pay).pack(pady=10)

    def show_products(category):
        for widget in center.winfo_children():
            widget.destroy()
        for p in products:
            if p["category"]==category:
                card = tk.Frame(center,bg="white",highlightbackground="black", highlightthickness=2)
                card.pack(fill="x", padx=40, pady=15, ipadx=10, ipady=10)
                tk.Frame(card,bg=p["color"], width=80, height=80).pack(side="left", padx=10)
                tk.Label(card,text=p["name"], font=("Arial",20,"bold"), bg="white").pack(side="left", padx=10)
                tk.Label(card,text=f"${p['price']:.2f}", font=("Arial",18), bg="white").pack(side="left")
                qv = tk.IntVar(value=1)
                tk.Label(card,text="Qty:", font=("Arial",16), bg="white").pack(side="left", padx=(10,5))
                tk.Entry(card,textvariable=qv,width=4,font=("Arial",16)).pack(side="left")
                tk.Button(card,text="Add", font=("Arial",16,"bold"), bg="#b6ff7a", width=6,
                          command=lambda p=p,qv=qv:add_to_cart(p,qv)).pack(side="right", padx=10)
                # stock label
                stock_count = stock_data[p["name"]]
                color = "green" if stock_count>10 else "orange" if stock_count>5 else "red"
                stock_label = tk.Label(card,text=f"Stock: {stock_count}", font=("Arial",16,"bold"), bg="white", fg=color)
                stock_label.pack(side="right", padx=10)
                product_stock_labels[p["name"]] = stock_label

    for cat in ["Juice","Veg","Fastfood","Grocery"]:
        tk.Button(left,text=cat,font=("Arial",18,"bold"),width=12,bg="#f5f5f5",
                  command=lambda c=cat: show_products(c)).pack(pady=15,padx=10)
    show_products("Juice")

# ------------------------ MANAGER VIEW ------------------------
def manager_view(parent):
    frame = tk.Frame(parent,bg="#f0f0f0")
    frame.pack(fill="both", expand=True)
    left = tk.Frame(frame,bg="#d9d9d9", width=250)
    left.pack(side="left", fill="y")
    right = tk.Frame(frame,bg="#ffffff")
    right.pack(side="left", fill="both", expand=True)

    daily_sales = {"Mon":7865,"Tue":7589,"Wed":8978,"Thu":8769,"Fri":7823,"Sat":10987,"Sun":11872}

    def clear_right():
        for w in right.winfo_children():
            w.destroy()

    def show_sales():
        clear_right()
        profit = total_sales*0.3
        tk.Label(right,text="💰 Sales Overview", font=("Arial",28,"bold"), bg="white").pack(pady=40)
        tk.Label(right,text=f"Total Sales: ${total_sales:.2f}", font=("Arial",22), bg="white").pack(pady=10)
        tk.Label(right,text=f"Profit (30%): ${profit:.2f}", font=("Arial",22), bg="white", fg="#4CAF50").pack(pady=10)

    def show_daily_sales():
        clear_right()
        tk.Label(right,text="📈 Daily Sales (7 days)", font=("Arial",28,"bold"), bg="white").pack(pady=20)
        for day, val in daily_sales.items():
            tk.Label(right, text=f"{day}: ${val}", font=("Arial",20), bg="white").pack(pady=5)

    def show_items():
        clear_right()
        tk.Label(right,text="📦 Items Sold", font=("Arial",28,"bold"), bg="white").pack(pady=30)
        if not sales_data:
            tk.Label(right,text="No sales yet.", font=("Arial",20), bg="white").pack(pady=20)
        else:
            for name, qty in sales_data.items():
                tk.Label(right,text=f"{name}: {qty} sold", font=("Arial",20), bg="white").pack(pady=5)

    def show_most_sold():
        clear_right()
        tk.Label(right,text="🏆 Most Sold Item", font=("Arial",28,"bold"), bg="white").pack(pady=40)
        if not sales_data:
            tk.Label(right,text="No sales yet.", font=("Arial",20), bg="white").pack(pady=20)
        else:
            top_item = max(sales_data,key=sales_data.get)
            qty = sales_data[top_item]
            tk.Label(right,text=f"{top_item} — {qty} sold", font=("Arial",26,"bold"), bg="white", fg="#ff7f50").pack(pady=30)

    for txt,cmd in [("Sales",show_sales),("Daily Sales",show_daily_sales),("Items Sold",show_items),("Most Sold",show_most_sold)]:
        tk.Button(left,text=txt,font=("Arial",20,"bold"),width=14,bg="#f5f5f5", command=cmd).pack(pady=25,padx=10)
    show_sales()

# ------------------------ SAFI (FINANCE) VIEW ------------------------
def safi_view(parent):
    frame = tk.Frame(parent,bg="#f0f0f0")
    frame.pack(fill="both",expand=True)
    left = tk.Frame(frame,bg="#d9d9d9", width=250)
    left.pack(side="left", fill="y")
    right = tk.Frame(frame,bg="#ffffff")
    right.pack(side="left", fill="both", expand=True)

    monthly_profit = 150000
    balance = [monthly_profit]
    salaries = {"Cleaner1":1500,"Cleaner2":1500,"Worker1":2000,"Worker2":2000,"Worker3":2000,"Manager":4000,"Delivery1":2000,"Delivery2":2000,"Guard":1000}
    bills = {"Electricity":90000,"Water":4500,"Rent":25000}

    balance_label = tk.Label(right, text=f"Balance: ${balance[0]:,}", font=("Arial",24,"bold"), bg="white")
    balance_label.pack(anchor="ne", padx=20, pady=10)

    content_frame = tk.Frame(right,bg="white")
    content_frame.pack(fill="both", expand=True, padx=20, pady=10)

    def pay_and_remove(name,amount,dictionary,frame_box):
        if balance[0]>=amount:
            balance[0]-=amount
            balance_label.config(text=f"Balance: ${balance[0]:,}")
            messagebox.showinfo("Paid", f"{name} has been paid ${amount:,}")
            frame_box.destroy()
            dictionary.pop(name)
        else:
            messagebox.showwarning("Insufficient Balance", f"Not enough balance to pay {name}")

    def clear_content():
        for w in content_frame.winfo_children():
            w.destroy()

    def show_monthly_profit():
        clear_content()
        tk.Label(content_frame,text="📈 Monthly Profit", font=("Arial",28,"bold"), bg="white").pack(pady=40)
        tk.Label(content_frame,text=f"${monthly_profit:,}", font=("Arial",24), bg="white", fg="#4CAF50").pack(pady=20)

    def show_salaries():
        clear_content()
        tk.Label(content_frame,text="💼 Salaries", font=("Arial",28,"bold"), bg="white").pack(pady=20)
        for name,amount in list(salaries.items()):
            frame_box = tk.Frame(content_frame,bg="#f5f5f5", relief="ridge", bd=2)
            frame_box.pack(fill="x", pady=5, padx=50)
            tk.Label(frame_box,text=f"{name:<12} ${amount:,}", font=("Arial",20), bg="#f5f5f5").pack(side="left", padx=10)
            tk.Button(frame_box,text="Pay", bg="#4CAF50", fg="white",
                      command=lambda n=name,a=amount,d=salaries,f=frame_box: pay_and_remove(n,a,d,f)).pack(side="right", padx=10)

    def show_bills():
        clear_content()
        tk.Label(content_frame,text="💡 Due Bills", font=("Arial",28,"bold"), bg="white").pack(pady=20)
        for name,amount in list(bills.items()):
            frame_box = tk.Frame(content_frame,bg="#f5f5f5", relief="ridge", bd=2)
            frame_box.pack(fill="x", pady=5, padx=50)
            tk.Label(frame_box,text=f"{name:<12} ${amount:,}", font=("Arial",20), bg="#f5f5f5").pack(side="left", padx=10)
            tk.Button(frame_box,text="Pay", bg="#4CAF50", fg="white",
                      command=lambda n=name,a=amount,d=bills,f=frame_box: pay_and_remove(n,a,d,f)).pack(side="right", padx=10)

    def show_stock():
        clear_content()
        tk.Label(content_frame,text="📦 Stock Management", font=("Arial",28,"bold"), bg="white").pack(pady=20)
        for name in stock_data:
            frame_box = tk.Frame(content_frame,bg="#f5f5f5", relief="ridge", bd=2)
            frame_box.pack(fill="x", pady=5, padx=50)
            qty = stock_data[name]
            cost = round((next(p["price"] for p in products if p["name"]==name)*0.3)*10,2)
            tk.Label(frame_box,text=f"{name:<12} | Stock: {qty} | Restock Cost: ${cost}", font=("Arial",20), bg="#f5f5f5").pack(side="left", padx=10)
            def restock(n=name, f=frame_box, c=cost):
                if balance[0]>=c:
                    balance[0]-=c
                    stock_data[n]+=10
                    balance_label.config(text=f"Balance: ${balance[0]:,}")
                    messagebox.showinfo("Restocked", f"{n} stock increased by 10")
                    f.destroy()
                else:
                    messagebox.showwarning("Balance","Not enough balance to restock")
            tk.Button(frame_box,text="Restock 10", bg="#4CAF50", fg="white", command=restock).pack(side="right", padx=10)

    for txt,cmd in [("Monthly Profit",show_monthly_profit),
                     ("Salaries",show_salaries),
                     ("Due Bills",show_bills),
                     ("Stock",show_stock)]:
        tk.Button(left,text=txt,font=("Arial",20,"bold"),width=14,bg="#f5f5f5", command=cmd).pack(pady=25,padx=10)

    show_monthly_profit()

# ------------------------ LOGOUT ------------------------
def logout(frame):
    frame.pack_forget()
    login_frame.pack(expand=True, fill="both")
    username_entry.delete(0, tk.END)
    password_entry.delete(0, tk.END)
