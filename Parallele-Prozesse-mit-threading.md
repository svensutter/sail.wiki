Parallele Threads werden in Python am besten mit threading gelöst. Das heisst, wir erstellen ein Objekt, dass von threading.Thread erbt und überschreiben dort die run-Methode. Um das Programm dann solange anzuhalten, bis alle Threads fertig sind, wird die join-Methode für jede Instanz aktiviert.

**Bsp.-Script**

    import threading
    import time

    class count(threading.Thread):
        zaehler = 0
        print "Ich beginne zu zaehlen"
        def run(self):
            while self.zaehler <= 1000:
                self.zaehler = self.zaehler + self.schritt
                print "Aktuelle Zahl: " + str(self.zaehler)
                time.sleep(1)


    A = count()
    B = count()

    A.schritt = 30
    B.schritt = 50

    meine_threads = []


    A.start()
    meine_threads.append(A) # append fuegt ein Element in Liste an, hier also die Instanz

    B.start()
    meine_threads.append(B)

    for t in meine_threads:
        t.join() # hier wird also fuer jedes Listenelement das Join-Kommando gesetzt, also wird hier solange gewartet, bis alle threads fertig sind

    print "Alles fertig!"