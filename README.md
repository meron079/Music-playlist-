
class Node:
    def __init__(self, title, artist):
        self.title = title
        self.artist = artist
        self.next = None 
        
class Playlist:
    def __init__(self):
        self.head = None

    def add_song(self, title, artist):
        new_song = Node(title, artist)
        if self.head is None:
            self.head = new_song
        else:
            current = self.head
            while current.next:
                current = current.next
            current.next = new_song

    def show_playlist(self):
        current = self.head
        if current is None:
            print("The playlist is empty.")
        else:
            print("--- My Playlist ---")
            while current:
                print(f"Title: {current.title}, Artist: {current.artist}")
                current = current.next
            print("-------------------")

    def delete_song(self, title):
        current = self.head
        previous = None

        if current and current.title == title:
            self.head = current.next
            print(f"Deleted '{title}' from the playlist.")
            return

        while current and current.title != title:
            previous = current
            current = current.next

        if current is None:
            print(f"'{title}' not found in the playlist.")
            return

        previous.next = current.next
        print(f"Deleted '{title}' from the playlist.")


if __name__ == "__main__":
    playlist = Playlist()

    playlist.add_song("Bohemian Rhapsody", "Queen")
    playlist.add_song("Stairway to Heaven", "Led Zeppelin")
    playlist.add_song("Imagine", "John Lennon")
    playlist.add_song("Hotel California", "Eagles")

    print("Playlist after adding songs:")
    playlist.show_playlist()

    playlist.delete_song("Imagine")

    print("\nPlaylist after deleting a song:")
    playlist.show_playlist()
