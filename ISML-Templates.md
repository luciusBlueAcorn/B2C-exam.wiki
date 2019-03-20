## PROMPT
Can create reusable code using ISML Templates

## Docs

[working with ISML Templates](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/SiteDevelopment/WorkingwithTemplates.html?resultof=%22%69%73%6d%6c%22%20%22%74%65%6d%70%6c%61%74%65%22%20%22%74%65%6d%70%6c%61%74%22%20)

[ISML](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/ISML/ISML.html)

`Developing for Digital 1 Module 5`

## Example

```
<isinclude template="/components/modules" />
<div class="primary-images col-12 col-md-6">
    <div id="pdpCarousel-${product.id}" class="carousel main">
        <isloop items="${product.images['large']}" var="image" status="loopStatus">
            <div class='carousel-slide <isif condition="${loopStatus.index == 0}">active</isif>'>
                <img src="${image.url}" class="d-block img-fluid" alt="${image.alt}" itemprop="image" />
                <isif condition="${pdict.enableZoom && !!product.images['hi-res'].length}">
                    <i class='icon-pdp-zoom pull-right d-none d-md-block' title="zoom"></i>
                </isif>
            </div>
        </isloop>
    </div>

    <isif condition="${pdict.enableZoom && !!product.images['hi-res'].length}">
        <isinclude template="product/components/imageZoomCarouselModal" />
    </isif>

    <isif condition="${pdict.enableBadges}">
        <isbadge p_json="${product.badges}"/>
    </isif>

    <isif condition="${!isQuickView}" >
        <ul id="pdpCarousel-thumbnails-${product.id}" class="carousel thumbnails">
            <isloop items="${product.images['small']}" var="image" status="loopStatus">
                <li class='carousel-slide <isif condition="${loopStatus.index == 0}">active</isif>'>
                    <img src="${image.url}" class="d-block img-fluid" alt="${image.alt}" itemprop="image" />
                </li>
            </isloop>
        </ul>
    </isif>

</div>

```

## Reusable Code

* [isinclude](https://github.com/luciusBlueAcorn/B2C-exam/wiki/-isinclude---)
* `<isdecorate>`
* [ismodule](https://github.com/luciusBlueAcorn/B2C-exam/wiki/-ismodule---)
* [iscomponent](https://github.com/luciusBlueAcorn/B2C-exam/wiki/iscomponent)