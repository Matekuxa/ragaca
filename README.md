using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

// ------------------------------------------------------------
// DOMAIN LAYER
// ------------------------------------------------------------
namespace Domain
{
    public class Product
    {
        public int Id { get; set; }
        public string Name { get; set; } = string.Empty;
        public decimal Price { get; set; }
        public int Stock { get; set; }
        public int SupplierId { get; set; }
        public Supplier? Supplier { get; set; }
    }

    public class Supplier
    {
        public int Id { get; set; }
        public string Name { get; set; } = string.Empty;
        public string Address { get; set; } = string.Empty;
        public List<Product> Products { get; set; } = new();
    }
}

// ------------------------------------------------------------
// DATA LAYER
// ------------------------------------------------------------
namespace Data
{
    using Domain;

    public class AppDbContext : DbContext
    {
        public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

        public DbSet<Product> Products { get; set; }
        public DbSet<Supplier> Suppliers { get; set; }

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            modelBuilder.Entity<Product>()
                .HasOne(p => p.Supplier)
                .WithMany(s => s.Products)
                .HasForeignKey(p => p.SupplierId);
        }
    }
}

// ------------------------------------------------------------
// SERVICES LAYER
// ------------------------------------------------------------
namespace Services
{
    using Data;
    using Domain;

    public interface IInventoryService
    {
        IEnumerable<Product> GetAll();
        Product Add(Product product);
        Product? Update(int id, Product product);
        bool Delete(int id);
        IEnumerable<Product> GetByPrice(decimal price);
        IEnumerable<Product> GetBySupplier(int supplierId);
        IEnumerable<Product> SearchByName(string name);
    }

    public class InventoryService : IInventoryService
    {
        private readonly AppDbContext _context;

        public InventoryService(AppDbContext context)
        {
            _context = context;
        }

        public IEnumerable<Product> GetAll()
        {
            return _context.Products.Include(p => p.Supplier).ToList();
        }

        public Product Add(Product product)
        {
            _context.Products.Add(product);
            _context.SaveChanges();
            return product;
        }

        public Product? Update(int id, Product product)
        {
            var existing = _context.Products.Find(id);
            if (existing == null) return null;

            existing.Name = product.Name;
            existing.Price = product.Price;
            existing.Stock = product.Stock;
            existing.SupplierId = product.SupplierId;

            _context.SaveChanges();
            return existing;
        }

        public bool Delete(int id)
        {
            var product = _context.Products.Find(id);
            if (product == null) return false;

            _context.Products.Remove(product);
            _context.SaveChanges();
            return true;
        }

        public IEnumerable<Product> GetByPrice(decimal price)
        {
            return _context.Products
                .Include(p => p.Supplier)
                .Where(p => p.Price > price)
                .ToList();
        }

        public IEnumerable<Product> GetBySupplier(int supplierId)
        {
            return _context.Products
                .Include(p => p.Supplier)
                .Where(p => p.SupplierId == supplierId)
                .ToList();
        }

        public IEnumerable<Product> SearchByName(string name)
        {
            return _context.Products
                .Include(p => p.Supplier)
                .Where(p => p.Name.Contains(name))
                .ToList();
        }
    }
}

// ------------------------------------------------------------
// WEB API LAYER (Controller)
// ------------------------------------------------------------
namespace WebApiApp.Controllers
{
    using Domain;
    using Services;

    [ApiController]
    [Route("api/inventory")]
    public class InventoryController : ControllerBase
    {
        private readonly IInventoryService _service;

        public InventoryController(IInventoryService service)
        {
            _service = service;
        }

        // GET /api/inventory
        [HttpGet]
        public ActionResult<IEnumerable<Product>> GetAll()
        {
            return Ok(_service.GetAll());
        }

        // POST /api/inventory
        [HttpPost]
        public ActionResult<Product> Create([FromBody] Product product)
        {
            var created = _service.Add(product);
            return Ok(created);
        }

        // PUT /api/inventory/{id}
        [HttpPut("{id}")]
        public ActionResult<Product> Update(int id, [FromBody] Product product)
        {
            var updated = _service.Update(id, product);
            if (updated == null) return NotFound();
            return Ok(updated);
        }

        // DELETE /api/inventory/{id}
        [HttpDelete("{id}")]
        public IActionResult Delete(int id)
        {
            var success = _service.Delete(id);
            if (!success) return NotFound();
            return NoContent();
        }

        // GET /api/inventory/above-price/{price}   (required filter endpoint)
        [HttpGet("above-price/{price}")]
        public ActionResult<IEnumerable<Product>> GetAbovePrice(decimal price)
        {
            return Ok(_service.GetByPrice(price));
        }

        // ---------------- REQUIRED EXTRA ENDPOINTS (In-Memory mode) ----------------

        // GET /api/inventory/search?name=widget
        [HttpGet("search")]
        public ActionResult<IEnumerable<Product>> Search([FromQuery] string name)
        {
            return Ok(_service.SearchByName(name ?? string.Empty));
        }

        // GET /api/inventory/by-supplier/{id}
        [HttpGet("by-supplier/{id}")]
        public ActionResult<IEnumerable<Product>> GetBySupplier(int id)
        {
            return Ok(_service.GetBySupplier(id));
        }
    }
}

// ------------------------------------------------------------
// PROGRAM ENTRY POINT
// ------------------------------------------------------------
var builder = WebApplication.CreateBuilder(args);

// Register DbContext using In-Memory database (no migrations needed for this mode)
builder.Services.AddDbContext<Data.AppDbContext>(options =>
    options.UseInMemoryDatabase("InventoryDb"));

// Register the service layer for Dependency Injection
builder.Services.AddScoped<Services.IInventoryService, Services.InventoryService>();

builder.Services.AddControllers();

var app = builder.Build();

// Seed some sample data on startup
using (var scope = app.Services.CreateScope())
{
    var context = scope.ServiceProvider.GetRequiredService<Data.AppDbContext>();

    var supplier = new Domain.Supplier { Id = 1, Name = "Acme Supplies", Address = "123 Main St" };
    var product = new Domain.Product { Id = 1, Name = "Widget", Price = 9.99m, Stock = 100, SupplierId = supplier.Id };

    context.Suppliers.Add(supplier);
    context.Products.Add(product);
    context.SaveChanges();
}

app.UseAuthorization();
app.MapControllers();

app.Run();
