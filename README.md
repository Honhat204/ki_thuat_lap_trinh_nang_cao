## ki_thuat_lap_trinh_nang_cao
#code

import tkinter as tk

from tkinter import ttk, filedialog, messagebox

import os

import subprocess

import sys

# NODE(cấu trúc cây)

class Node:

    def __init__(self, path):
    
        self.path = path
        self.name = os.path.basename(path) if os.path.basename(path) else path
        self.is_file = os.path.isfile(path)
        self.children = []

# BUILD TREE (ĐỆ QUY xây dựng)

def build_tree(path):

    node = Node(path)

    if os.path.isdir(path):
        try:
            for item in os.listdir(path):
                full = os.path.join(path, item)
                child = build_tree(full)
                node.children.append(child)
        except:
            pass

    return node
# ICON

def get_icon(name, is_file):

    if not is_file:
        return "📁"

    name = name.lower()

    if name.endswith(".txt"):
        return "📄"
    elif name.endswith(".jpg") or name.endswith(".png"):
        return "🖼"
    elif name.endswith(".exe"):
        return "⚙"
    elif name.endswith(".mp3"):
        return "🎵"
    else:
        return "📄"

# SHOW TREE (hiển thị)

def show_tree(parent, node):

    icon = get_icon(node.name, node.is_file)

    item = tree.insert(
        parent,
        "end",
        text=f"{icon} {node.name}",
        values=(node.path,)
    )

    for child in node.children:
        show_tree(item, child)

# COUNT FILES (ĐỆ QUY) 

def count_files(node):

    if node.is_file:
        return 1

    total = 0

    for child in node.children:
        total += count_files(child)

    return total

# SEARCH + HIGHLIGHT

def search_item(item, keyword):

    name = tree.item(item, "text")[2:].lower()

    if keyword.lower() in name:

        tree.selection_set(item)
        tree.focus(item)
        tree.see(item)

        return True

    for child in tree.get_children(item):
        if search_item(child, keyword):
            return True

    return False


def find_file():

    keyword = entry.get()

    if keyword == "":
        messagebox.showwarning("Thông báo", "Nhập tên file")
        return

    for item in tree.get_children():
        if search_item(item, keyword):
            return

    messagebox.showerror("Kết quả", "Không tìm thấy file")

# OPEN FILE

def open_file(event=None):

    selected = tree.selection()

    if not selected:
        messagebox.showwarning("Thông báo", "Chọn file trước")
        return

    path = tree.item(selected[0])["values"][0]

    if os.path.isfile(path):

        try:
            if sys.platform == "win32":
                os.startfile(path)
            else:
                subprocess.call(["xdg-open", path])
        except:
            messagebox.showerror("Lỗi", "Không mở được file")

    else:
        messagebox.showinfo("Thông báo", "Đây là thư mục")

# CHOOSE FOLDER

def choose_folder():

    global root_node

    folder = filedialog.askdirectory()

    if not folder:
        return

    tree.delete(*tree.get_children())

    root_node = build_tree(folder)

    show_tree("", root_node)

    total = count_files(root_node)

    label_count.config(text=f"Tổng số file: {total}")

# GUI(giao dien)

root_node = None

app = tk.Tk()

app.title("Windows Explorer Mini - Đệ quy")

app.geometry("900x600")

app.configure(bg="#eef2f7")

# TITLE

title = tk.Label(

    app,
    
    text="QUẢN LÝ CÂY THƯ MỤC - ĐỆ QUY",
    
    font=("Segoe UI", 18, "bold"),
    
    bg="#eef2f7",
    
    fg="#cd4238"
)
title.pack(pady=10)

# TREEVIEW

tree = ttk.Treeview(app, columns=("path"))

tree.pack(fill="both", expand=True, padx=20, pady=10)

# DOUBLE CLICK OPEN

tree.bind("<Double-1>", open_file)


# LABEL COUNT
label_count = tk.Label(

    app,
    
    text="Tổng số file: 0",
    
    font=("Segoe UI", 12, "bold"),
    
    bg="#eef2f7",
    
    fg="green"
)
label_count.pack()

# FRAME BOTTOM (CUỐI FORM)

bottom_frame = tk.Frame(app, bg="#eef2f7")

bottom_frame.pack(side="bottom", pady=15)

entry = tk.Entry(bottom_frame, font=("Segoe UI", 12), width=30)

entry.grid(row=0, column=0, padx=10)

btn_choose = tk.Button(

    bottom_frame,
    
    text="Chọn ổ đĩa",
    
    command=choose_folder,
    
    bg="#f0aaef",
    
    font=("Segoe UI", 11),
    
    width=15
)
btn_choose.grid(row=0, column=1, padx=5)

btn_find = tk.Button(
    bottom_frame,
    
    text="Tìm thư mục và infile",
    
    command=find_file,
    
    bg="#f36c6c",
    
    fg="white",
    
    font=("Segoe UI", 11),
    
    width=15
)
btn_find.grid(row=0, column=2, padx=5)

btn_open = tk.Button(

    bottom_frame,
    
    text="Chọn file",
    
    command=open_file,
    
    bg="#34a853",
    
    fg="white",
    
    font=("Segoe UI", 11),
    
    width=15
)

btn_open.grid(row=0, column=3, padx=5)

# RUN
app.mainloop()
