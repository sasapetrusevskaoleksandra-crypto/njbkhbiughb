using System;
using System.Collections.Generic;

namespace CinemaLab
{
    // Базовий клас
    public abstract class VideoContent
    {
        private static int _totalCount = 0;
        private readonly string _id;
        private string _title;
        private int _duration;

        public int Duration => _duration;
        public static int TotalCount => _totalCount;

        protected VideoContent(string id, string title, int duration)
        {
            _id = id;
            _title = title;
            _duration = duration;
            _totalCount++;
        }

        public virtual string GetInfo() => $"ID: {_id}, Назва: {_title}, Тривалість: {_duration} хв";

        public bool IsLong() => _duration > 90;
    }

    // Похідний клас Фільм
    public class Movie : VideoContent
    {
        private string _genre;

        public Movie(string id, string title, int duration, string genre)
            : base(id, title, duration) => _genre = genre;

        public override string GetInfo() => base.GetInfo() + $", Жанр: {_genre} (Фільм)";
    }

    // Похідний клас Серіал
    public class Series : VideoContent
    {
        private int _seasons;

        public Series(string id, string title, int duration, int seasons)
            : base(id, title, duration) => _seasons = seasons;

        public override string GetInfo() => base.GetInfo() + $", Сезонів: {_seasons} (Серіал)";
    }

    class Program
    {
        static void Main()
        {
            Console.OutputEncoding = System.Text.Encoding.UTF8;

            // Список базового типу (Поліморфізм)
            List<VideoContent> catalog = new List<VideoContent>
            {
                new Movie("M001", "Інтерстеллар", 169, "Наукова фантастика"),
                new Movie("M002", "Шрек", 90, "Мультфільм"),
                new Series("S001", "Офіс", 22, 9),
                new Series("S002", "Гра Престолів", 60, 8)
            };

            int totalDuration = 0;
            int longContentCount = 0;

            Console.WriteLine("--- Каталог контенту ---");
            foreach (var item in catalog)
            {
                // Поліморфний виклик GetInfo
                Console.WriteLine(item.GetInfo());

                totalDuration += item.Duration;
                if (item.IsLong()) longContentCount++;
            }

            Console.WriteLine("\n--- Статистика ---");
            Console.WriteLine($"Загальна кількість об'єктів: {VideoContent.TotalCount}");
            Console.WriteLine($"Загальна тривалість: {totalDuration} хв");
            Console.WriteLine($"Кількість 'довгого' контенту (>90 хв): {longContentCount}");
        }
    }
}
