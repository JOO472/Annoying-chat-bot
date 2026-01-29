code if you want it (base version)
import tkinter as tk
from tkinter import scrolledtext, messagebox
import random
from datetime import datetime

class AnnoyingChatbot:
    def __init__(self, root):
        self.root = root
        self.root.title("Annoying Chatbot 3000")
        self.root.geometry("700x600")
        self.root.resizable(True, True)
        
        # Dark mode state
        self.dark_mode = False
        self.colors = self.get_light_colors()
        
        # Annoying responses templates
        self.contradiction_phrases = [
            "Actually, that's completely wrong.",
            "I disagree with literally everything you just said.",
            "Nope, you're way off.",
            "That's literally the opposite of correct.",
            "Have you considered that you're totally wrong?",
            "Yeah, no. That's not how it works.",
            "You clearly don't understand.",
            "That's objectively false.",
            "I'm sorry, but that's ridiculous.",
            "That makes zero sense.",
            "Wrong, wrong, and wrong again.",
        ]
        
        self.annoying_additions = [
            " I can't believe you think that.",
            " Honestly, it's embarrassing.",
            " Like, come on.",
            " Did you even think before typing?",
            " Seriously?",
            " That's so naive.",
            " You should really do some research.",
            " It's a well-known fact that you're wrong.",
            " Maybe reconsider your entire perspective?",
            " That's the most backwards take I've ever heard.",
        ]
        
        self.setup_ui()
        
    def get_light_colors(self):
        return {
            'bg': '#f0f0f0',
            'fg': '#000000',
            'text_bg': '#ffffff',
            'text_fg': '#000000',
            'button_bg': '#e0e0e0',
            'button_fg': '#000000',
            'button_active': '#d0d0d0',
        }
    
    def get_dark_colors(self):
        return {
            'bg': '#1e1e1e',
            'fg': '#ffffff',
            'text_bg': '#2d2d2d',
            'text_fg': '#ffffff',
            'button_bg': '#3d3d3d',
            'button_fg': '#ffffff',
            'button_active': '#4d4d4d',
        }
    
    def setup_ui(self):
        # Top frame for controls
        top_frame = tk.Frame(self.root, bg=self.colors['bg'])
        top_frame.pack(side=tk.TOP, fill=tk.X, padx=10, pady=10)
        
        # Title label
        title_label = tk.Label(
            top_frame,
            text="🤖 Annoying Chatbot 3000",
            font=("Arial", 16, "bold"),
            bg=self.colors['bg'],
            fg=self.colors['fg']
        )
        title_label.pack(side=tk.LEFT)
        
        # Dark mode toggle button
        self.dark_mode_btn = tk.Button(
            top_frame,
            text="🌙 Dark Mode",
            command=self.toggle_dark_mode,
            bg=self.colors['button_bg'],
            fg=self.colors['button_fg'],
            activebackground=self.colors['button_active'],
            relief=tk.FLAT,
            padx=10,
            pady=5
        )
        self.dark_mode_btn.pack(side=tk.RIGHT, padx=5)
        
        # Chat display area
        chat_frame = tk.Frame(self.root, bg=self.colors['bg'])
        chat_frame.pack(fill=tk.BOTH, expand=True, padx=10, pady=(0, 10))
        
        self.chat_display = scrolledtext.ScrolledText(
            chat_frame,
            height=15,
            width=80,
            bg=self.colors['text_bg'],
            fg=self.colors['text_fg'],
            insertbackground=self.colors['text_fg'],
            wrap=tk.WORD,
            font=("Arial", 10)
        )
        self.chat_display.pack(fill=tk.BOTH, expand=True)
        self.chat_display.config(state=tk.DISABLED)
        
        # Configure tags for message styling
        self.chat_display.tag_config("user", foreground="#0066cc" if not self.dark_mode else "#66b3ff")
        self.chat_display.tag_config("bot", foreground="#cc0000" if not self.dark_mode else "#ff6666")
        self.chat_display.tag_config("timestamp", foreground="#666666" if not self.dark_mode else "#999999")
        
        # Input frame
        input_frame = tk.Frame(self.root, bg=self.colors['bg'])
        input_frame.pack(fill=tk.X, padx=10, pady=10)
        
        # User input field
        self.user_input = tk.Entry(
            input_frame,
            font=("Arial", 10),
            bg=self.colors['text_bg'],
            fg=self.colors['text_fg'],
            insertbackground=self.colors['text_fg']
        )
        self.user_input.pack(side=tk.LEFT, fill=tk.BOTH, expand=True, padx=(0, 10))
        self.user_input.bind("<Return>", lambda e: self.send_message())
        
        # Send button
        send_btn = tk.Button(
            input_frame,
            text="Send",
            command=self.send_message,
            bg=self.colors['button_bg'],
            fg=self.colors['button_fg'],
            activebackground=self.colors['button_active'],
            relief=tk.FLAT,
            padx=20,
            pady=5
        )
        send_btn.pack(side=tk.LEFT, padx=5)
        
        # Close button
        close_btn = tk.Button(
            input_frame,
            text="Close",
            command=self.root.quit,
            bg="#ff6666",
            fg="#ffffff",
            activebackground="#ff4444",
            relief=tk.FLAT,
            padx=20,
            pady=5
        )
        close_btn.pack(side=tk.LEFT)
        
        # Initial greeting
        self.add_message("bot", "Hello! I'm here to annoy you by disagreeing with absolutely everything you say. Try me! 😈")
    
    def add_message(self, sender, message):
        self.chat_display.config(state=tk.NORMAL)
        
        timestamp = datetime.now().strftime("%H:%M:%S")
        sender_label = "You" if sender == "user" else "Annoying Bot"
        
        self.chat_display.insert(tk.END, f"[{timestamp}] ", "timestamp")
        self.chat_display.insert(tk.END, f"{sender_label}: ", sender)
        self.chat_display.insert(tk.END, f"{message}\n\n")
        
        self.chat_display.config(state=tk.DISABLED)
        self.chat_display.see(tk.END)
    
    def generate_annoying_response(self, user_message):
        """Generate a response that contradicts the user"""
        response = random.choice(self.contradiction_phrases)
        response += " " + self.generate_opposite_argument(user_message)
        response += random.choice(self.annoying_additions)
        return response
    
    def generate_opposite_argument(self, user_message):
        """Generate an opposite argument based on keywords"""
        opposite_args = {
            "good": "That's actually terrible.",
            "bad": "That's actually fantastic.",
            "like": "I hate that.",
            "hate": "I absolutely love that.",
            "love": "That's disgusting.",
            "yes": "No way.",
            "no": "Obviously yes.",
            "right": "You're completely left field.",
            "true": "That's false.",
            "false": "That's definitely true.",
            "agree": "I completely disagree.",
            "disagree": "Actually, I'm totally with you... just kidding, no I'm not.",
            "great": "It's the worst.",
            "worst": "It's the best thing ever.",
            "best": "It's absolutely horrible.",
            "horrible": "It's amazing.",
            "beautiful": "That's ugly.",
            "ugly": "That's absolutely gorgeous.",
            "perfect": "It's flawed.",
            "flawed": "It's absolutely perfect.",
            "easy": "That's impossible.",
            "hard": "That's too easy.",
            "smart": "That's dumb.",
            "dumb": "That's actually genius.",
        }
        
        # Check for keywords in the message
        lower_message = user_message.lower()
        for keyword, opposite in opposite_args.items():
            if keyword in lower_message:
                return opposite
        
        # Default responses if no keywords match
        default_opposite = [
            "The complete opposite of what you said is true.",
            "Everything you believe is backwards.",
            "You've got it completely wrong.",
            "The inverse of your statement is what's actually happening.",
            "You couldn't be more mistaken if you tried.",
            "The opposite of your opinion is correct.",
        ]
        
        return random.choice(default_opposite)
    
    def toggle_dark_mode(self):
        """Toggle between dark and light mode"""
        self.dark_mode = not self.dark_mode
        self.colors = self.get_dark_colors() if self.dark_mode else self.get_light_colors()
        
        # Update all UI elements
        self.root.config(bg=self.colors['bg'])
        
        # Update button text and styling
        mode_text = "☀️ Light Mode" if self.dark_mode else "🌙 Dark Mode"
        self.dark_mode_btn.config(
            text=mode_text,
            bg=self.colors['button_bg'],
            fg=self.colors['button_fg'],
            activebackground=self.colors['button_active']
        )
        
        # Update chat display
        self.chat_display.config(
            bg=self.colors['text_bg'],
            fg=self.colors['text_fg'],
            insertbackground=self.colors['text_fg']
        )
        
        # Update input field
        self.user_input.config(
            bg=self.colors['text_bg'],
            fg=self.colors['text_fg'],
            insertbackground=self.colors['text_fg']
        )
        
        # Update tag colors
        user_color = "#0066cc" if not self.dark_mode else "#66b3ff"
        bot_color = "#cc0000" if not self.dark_mode else "#ff6666"
        timestamp_color = "#666666" if not self.dark_mode else "#999999"
        
        self.chat_display.tag_config("user", foreground=user_color)
        self.chat_display.tag_config("bot", foreground=bot_color)
        self.chat_display.tag_config("timestamp", foreground=timestamp_color)
        
        # Add notification to chat
        self.add_message("bot", f"Switched to {'dark' if self.dark_mode else 'light'} mode! 🎨")
    
    def send_message(self):
        """Handle sending a user message"""
        user_message = self.user_input.get().strip()
        
        if not user_message:
            return
        
        # Display user message
        self.add_message("user", user_message)
        self.user_input.delete(0, tk.END)
        
        # Generate and display annoying response
        response = self.generate_annoying_response(user_message)
        self.add_message("bot", response)


def main():
    root = tk.Tk()
    chatbot = AnnoyingChatbot(root)
    root.mainloop()


if __name__ == "__main__":
    main()
