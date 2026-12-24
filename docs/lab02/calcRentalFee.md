float calcRentalFee(Dvd[] dvds, Customer customer)
{
    float total = 0;
    for (int i = 0; i < dvds.length; i++)
    {
        total += dvds[i].price;
    }
    if (dvds.length > 10) {
        total *= 0.8;
    } else if (dvds.length > 5) {
        total *= 0.9;
    }
    if (customer.isPremium()) {
        total *= 0.9;
    }
    return total;
}
