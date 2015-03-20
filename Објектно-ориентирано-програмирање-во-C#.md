### Цели на вежбата

- Пишување едноставни класи во C#
- Имплементација и користење на својства (Properties)
- Композиција со користење на `List<T>`

Да се развие класа за работа со песни и албуми од песни. За секоја песна се чува името на песната, должината (во секунди) и рејтинг. Албумот има име, година на издавање и листа со песни.

Во класата албум да се напишат следните методи:
* `addSong` - за додавање нова песна во албумот
* `findSong` - за пребарување песна во албумот (ако не се пронајде песната се фрла исклучок од тип `SongNotFoundException`)
```csharp
class Song
{
    public string Name { get ; set ; }
    public float Rating { get ; set ; }
    public int Duration { get ; set ; }
    public Song () { }
    public Song ( string name , float rating , int duration )
    {
        Name = name ;
        Rating = rating ;
        Duration = duration ;
    }
    public override string ToString ()
    {
        return string . Format ( " {0} - {1} " , Name , Duration ) ;
    }
}
```