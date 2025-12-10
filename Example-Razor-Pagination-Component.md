## Requirements

Bootstrap 5

## Component

```csharp
@model BenBristow.EntityFrameworkCore.Pagination.Models.PaginationResult
@if (Model.PageCount > 1)
{
    var maxDisplayPages = Math.Min(10, Model.PageCount);
    var startPage = 1;
    var endPage = Model.PageCount;

    if (Model.PageCount > maxDisplayPages)
    {
        var halfWindow = maxDisplayPages / 2;
        startPage = Math.Max(1, Model.Page - halfWindow);
        endPage = Math.Min(Model.PageCount, startPage + maxDisplayPages - 1);

        if (endPage - startPage < maxDisplayPages - 1)
        {
            startPage = Math.Max(1, endPage - maxDisplayPages + 1);
        }
    }

    <nav aria-label="Page navigation">
        <ul class="pagination justify-content-center">
            <li class="page-item @(Model.Page == 1 ? "disabled" : "")">
                <a class="page-link" href="?page=@(Model.Page - 1)" aria-label="Previous">
                    <span aria-hidden="true">&laquo;</span>
                </a>
            </li>

            @if (startPage > 1)
            {
                <li class="page-item">
                    <a class="page-link" href="?page=1">1</a>
                </li>
                @if (startPage > 2)
                {
                    <li class="page-item disabled">
                        <span class="page-link">...</span>
                    </li>
                }
            }

            @for (var i = startPage; i <= endPage; i++)
            {
                <li class="page-item @(Model.Page == i ? "active" : "")">
                    <a class="page-link" href="?page=@i">@i</a>
                </li>
            }

            @if (endPage < Model.PageCount)
            {
                @if (endPage < Model.PageCount - 1)
                {
                    <li class="page-item disabled">
                        <span class="page-link">...</span>
                    </li>
                }

                <li class="page-item">
                    <a class="page-link" href="?page=@Model.PageCount">@Model.PageCount</a>
                </li>
            }

            <li class="page-item @(Model.Page == Model.PageCount ? "disabled" : "")">
                <a class="page-link" href="?page=@(Model.Page + 1)" aria-label="Next">
                    <span aria-hidden="true">&raquo;</span>
                </a>
            </li>
        </ul>
    </nav>
}
```

## Usage

```csharp
<partial name="Components/_PaginationControl" model="@Model.Results"/>
```