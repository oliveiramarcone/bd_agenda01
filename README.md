import tkinter as tk
from tkinter import ttk
import sqlite3


def init_db():
    conn = sqlite3.connect("tarefas.db")
    cursor = conn.cursor()
    cursor.execute('''CREATE TABLE IF NOT EXISTS tarefas (
                        id INTEGER PRIMARY KEY AUTOINCREMENT,
                        nome TEXT,
                        descricao TEXT,
                        data_inicio TEXT,
                        data_fim TEXT,
                        tipo TEXT,
                        situacao TEXT)''')
    conn.commit()
    conn.close()

def inserir_tarefa(nome, descricao, data_inicio, data_fim, tipo, situacao):
    conn = sqlite3.connect("tarefas.db")
    cursor = conn.cursor()
    cursor.execute("INSERT INTO tarefas (nome, descricao, data_inicio, data_fim, tipo, situacao) VALUES (?, ?, ?, ?, ?, ?)",
                   (nome, descricao, data_inicio, data_fim, tipo, situacao))
    conn.commit()
    conn.close()

def buscar_tarefas(filtro=""):
    conn = sqlite3.connect("tarefas.db")
    cursor = conn.cursor()
    if filtro.lower() == "todas":
        cursor.execute("SELECT * FROM tarefas")
    else:
        cursor.execute("SELECT * FROM tarefas WHERE nome LIKE ? OR descricao LIKE ?",
                       ('%' + filtro + '%', '%' + filtro + '%'))
    tarefas = cursor.fetchall()
    conn.close()
    return tarefas

def apagar_tarefa(tarefa_id):
    conn = sqlite3.connect("tarefas.db")
    cursor = conn.cursor()
    cursor.execute("DELETE FROM tarefas WHERE id=?", (tarefa_id,))
    conn.commit()
    conn.close()

def marcar_como_feita(tarefa_id):
    conn = sqlite3.connect("tarefas.db")
    cursor = conn.cursor()
    cursor.execute("UPDATE tarefas SET situacao='Feito' WHERE id=?", (tarefa_id,))
    conn.commit()
    conn.close()



def aplicar_tema_escuro(root):
    root.configure(bg="#2b2b2b")

    style = ttk.Style()
    style.theme_use("clam")

    style.configure("TLabel", background="#2b2b2b", foreground="white", font=("Arial", 10))
    style.configure("TEntry", fieldbackground="#3c3f41", foreground="white", insertcolor="white")
    style.configure("TButton", background="#3c3f41", foreground="white", padding=6, relief="flat")
    style.map("TButton",
              background=[("active", "#ff0303")],
              foreground=[("active", "white")])

    style.configure("Treeview",
                    background="#3c3f41",
                    foreground="white",
                    fieldbackground="#3c3f41",
                    bordercolor="#444",
                    rowheight=25)
    style.map("Treeview",
              background=[("selected", "#4b6eaf")],
              foreground=[("selected", "white")])

    style.configure("Treeview.Heading",
                    background="#444",
                    foreground="white",
                    font=("Arial", 10, "bold"))


def atualizar_tabela():
    for item in tree.get_children():
        tree.delete(item)
    tarefas = buscar_tarefas(entry_busca.get())
    for tarefa in tarefas:
        tree.insert("", "end", values=tarefa)


def inserir_callback():
    nome = entry_nome.get()
    descricao = entry_descricao.get()
    data_inicio = entry_inicio.get()
    data_fim = entry_fim.get()
    tipo = entry_tipo.get()
    situacao = "Feito" if situacao_var.get() == 1 else "Não Feito"
    inserir_tarefa(nome, descricao, data_inicio, data_fim, tipo, situacao)
    atualizar_tabela()


def apagar_callback():
    selected_item = tree.selection()
    if selected_item:
        tarefa_id = tree.item(selected_item)["values"][0]
        apagar_tarefa(tarefa_id)
        atualizar_tabela()


def marcar_callback():
    selected_item = tree.selection()
    if selected_item:
        tarefa_id = tree.item(selected_item)["values"][0]
        marcar_como_feita(tarefa_id)
        atualizar_tabela()



init_db()
root = tk.Tk()
root.title("Gerenciador de Tarefas")

aplicar_tema_escuro(root)

# Campos
ttk.Label(root, text="Nome da Tarefa:").grid(row=0, column=0, sticky="w", padx=5, pady=2)
entry_nome = ttk.Entry(root)
entry_nome.grid(row=0, column=1, padx=5, pady=2)

ttk.Label(root, text="Descrição da Tarefa:").grid(row=1, column=0, sticky="w", padx=5, pady=2)
entry_descricao = ttk.Entry(root)
entry_descricao.grid(row=1, column=1, padx=5, pady=2)

ttk.Label(root, text="Data de Início (AAAA-MM-DD):").grid(row=2, column=0, sticky="w", padx=5, pady=2)
entry_inicio = ttk.Entry(root)
entry_inicio.grid(row=2, column=1, padx=5, pady=2)

ttk.Label(root, text="Data de Fim (AAAA-MM-DD):").grid(row=3, column=0, sticky="w", padx=5, pady=2)
entry_fim = ttk.Entry(root)
entry_fim.grid(row=3, column=1, padx=5, pady=2)

ttk.Label(root, text="Tipo da Tarefa:").grid(row=4, column=0, sticky="w", padx=5, pady=2)
entry_tipo = ttk.Entry(root)
entry_tipo.grid(row=4, column=1, padx=5, pady=2)

ttk.Label(root, text="Situação:").grid(row=5, column=0, sticky="w", padx=5, pady=2)
situacao_var = tk.IntVar(value=0)
ttk.Radiobutton(root, text="Não Feito", variable=situacao_var, value=0).grid(row=5, column=1, sticky="w")
ttk.Radiobutton(root, text="Feito", variable=situacao_var, value=1).grid(row=5, column=2, sticky="w")

# Botões
ttk.Button(root, text="Inserir Tarefa", command=inserir_callback).grid(row=6, column=1, pady=5)
ttk.Button(root, text="Apagar Tarefa", command=apagar_callback).grid(row=6, column=2, pady=5)
ttk.Button(root, text="Marcar como Feita", command=marcar_callback).grid(row=6, column=3, pady=5)

# Busca
ttk.Label(root, text="Buscar:").grid(row=7, column=0, padx=5, pady=5, sticky="e")
entry_busca = ttk.Entry(root)
entry_busca.grid(row=7, column=1, padx=5, pady=5)
ttk.Button(root, text="Buscar Tarefas", command=atualizar_tabela).grid(row=7, column=2, padx=5, pady=5)

# Tabela
cols = ("ID", "Nome", "Descrição", "Data Início", "Data Fim", "Tipo", "Situação")
tree = ttk.Treeview(root, columns=cols, show="headings")
for col in cols:
    tree.heading(col, text=col)
tree.grid(row=8, column=0, columnspan=4, sticky="nsew", padx=10, pady=10)

# Ajustar redimensionamento
root.grid_rowconfigure(8, weight=1)
root.grid_columnconfigure(1, weight=1)
root.grid_columnconfigure(2, weight=1)

# Carregar tarefas
atualizar_tabela()

root.mainloop()
